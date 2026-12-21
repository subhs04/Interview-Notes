# 03 — Docker & Kubernetes Essentials (Containers, JVM Ergonomics, Probes & Graceful Shutdown)

> **Tracker ID:** `CL-03`  
> **Prerequisites:** `CL-01` (AWS VPC/ALB/ECS/EKS), `CL-02` (Cloud Foundry Diego & Buildpack Memory Calculator)  
> **Pinned Stack:** Docker 27 · Kubernetes 1.31 · `cgroup v2` · Java 21 · Spring Boot 3.4.x

---

## 1. Concept / Mental Model

When migrating `order-service` and `payment-service` off Cloud Foundry (`CL-02`) onto AWS EKS (`CL-01`), **you trade PaaS magic for explicit container and orchestration contracts**:

1. **Docker (Build & Runtime Isolation):** Packages a deterministic OCI image (`order-service:git-sha`), strips build tools/compilers via multi-stage builds, runs as a non-root user, and relies on Linux `namespaces` (what the process can see) and `cgroups v2` (how much CPU/RAM it can consume).
2. **JVM Container Awareness:** The JVM is no longer alone on a dedicated VM—it lives inside a strict memory ceiling (`limits.memory`) and CPU quota (`limits.cpu`). Misconfigured `-Xmx` or thread pools cause silent CFS CPU throttling or sudden `OOMKilled` (exit code 137).
3. **Kubernetes (Desired-State Control Loop):** Declaratively reconciles your desired state (`3 replicas of order-service`) against actual cluster state across AZs—handling scheduling, service discovery (`ClusterIP`), L7 ingress (`ALB`), zero-downtime rollouts, autoscaling (`HPA`), and graceful drain (`preStop` + `SIGTERM`).

> **Core Mental Model:** A Kubernetes `Pod` is **ephemeral**—treat it like cattle, not a VM. Every Pod can be killed during a deployment, autoscaled down, or evicted during a node upgrade at any second. Production reliability comes from aligning **JVM memory**, **Startup/Readiness/Liveness probes**, **PDBs**, and **graceful connection draining** so Pod churn causes zero dropped HTTP requests.

---

## 2. How It Works (Internals & Architecture)

### 2.1 Docker Layers, Multi-Stage Builds & Spring Boot 3.4 Layered JARs

An OCI image is an immutable stack of **read-only filesystem layers** (overlayFS) plus a thin writable container layer at runtime. Docker caches each `Dockerfile` instruction; if a layer changes, **every subsequent layer invalidates and rebuilds**.

For a 60 MB Spring Boot fat JAR, copying the monolithic JAR directly into `FROM eclipse-temurin:21-jre` means a 1-line change in `OrderController.java` forces CI and every EKS node to re-push/re-pull all 60 MB of unchanged Spring/Hibernate/Jackson dependencies.

**Spring Boot 3.4 Layered JARs (`layertools`)** split the fat JAR in order of change frequency (least frequently changed at the bottom):
1. `dependencies` (~50 MB — Maven/Gradle third-party JARs, rarely changes)
2. `spring-boot-loader` (~200 KB — Boot launcher classes)
3. `snapshot-dependencies` (internal SNAPSHOT libs)
4. `application` (~500 KB — your compiled `order-service` classes & `application.yml`, changes every commit)

*(Bonus in Spring Boot 3.3+/3.4: **AppCDS (Class Data Sharing)** or **Spring AOT** can be baked into the image build stage to cut JVM startup time by 30–40%, reducing K8s autoscaling lag.)*

#### Base Image Security & Footprint
- **Avoid `ubuntu` / `openjdk:21-jdk` in prod:** Ships `bash`, `curl`, `apt`, compilers (~400–800 MB) → huge CVE surface and slow EKS cold node pulls.
- **Alpine (`eclipse-temurin:21-jre-alpine`):** Tiny (~160 MB) using `musl libc` instead of `glibc`. Occasionally breaks JNI/native libs (e.g., RocksDB, Netty `epoll`, DNS resolver quirks).
- **Distroless (`gcr.io/distroless/java21-debian12:nonroot`):** Contains *only* `glibc`, OpenJDK JRE, CA certs, and `/etc/passwd`—**no shell, no package manager** (~200 MB). If an attacker achieves RCE inside `payment-service`, there is no `/bin/sh` or `curl` to pivot.

---

### 2.2 JVM Container Awareness (`cgroup v2` & Memory Sizing)

Since Java 10+ (and matured in Java 17/21 with full **`cgroup v2`** support), the JVM detects container limits automatically (`-XX:+UseContainerSupport`, enabled by default).

- **Do NOT hardcode `-Xmx` in `Dockerfile`:** If you bake `-Xmx1024m` and later shrink the K8s Pod limit to `1024Mi`, the JVM hits `OOMKilled` as soon as non-heap memory (Metaspace, Threads, Code Cache, Direct Buffers) allocates.
- **Use `-XX:MaxRAMPercentage=75.0` (and `-XX:InitialRAMPercentage=75.0`):** Sets max heap to 75% of the K8s `limits.memory` (leaving 25% headroom for Metaspace, thread stacks, GC native overhead, and Netty/Hikari buffers). Setting `InitialRAMPercentage == MaxRAMPercentage` avoids runtime heap resizing pauses.
- **Thread Stack Trap & Virtual Threads:** Each platform thread reserves up to `-Xss1M` native memory (actually committed lazily as stack pages touch RAM, ~256–512 KB active). With Java 21 Virtual Threads (`spring.threads.virtual.enabled=true`), Tomcat stops spawning 200+ OS threads and instead uses a tiny pool of carrier threads—slashing non-heap memory and improving density.

---

### 2.3 Kubernetes 1.31 Architecture: Control Plane vs. Worker Nodes

```text
  ┌─────────────────────────── K8s Control Plane (EKS Managed) ──────────────────────────┐
  │                                                                                      │
  │  kubectl / CI ──► [ kube-apiserver ] ◄────► [ etcd ] (Consistent Key-Value Store)    │
  │                     ▲      ▲      ▲                                                  │
  │                     │      │      └─ [ kube-controller-manager ] (ReplicaSet, Node)  │
  │                     │      └──────── [ kube-scheduler ] (Places Pending Pods)        │
  │                     └─────────────── [ cloud-controller-manager ] (AWS ALB/EBS)      │
  └─────────────────────────┬──────────────────────────────┬─────────────────────────────┘
                            │ (Watch API / HTTPS)          │
  ┌─────────────────────────▼──────────┐    ┌──────────────▼─────────────────────────────┐
  │ Worker Node (EC2 / Karpenter, AZ-a)│    │ Worker Node (AZ-b)                         │
  │  • kubelet (Pod lifecycle & probes)│    │  • kubelet                                 │
  │  • kube-proxy (Service iptables/   │    │  • kube-proxy                              │
  │    IPVS / eBPF routing)            │    │  • containerd                              │
  │  • containerd (OCI runtime)        │    │                                            │
  │  ┌──────────────────────────────┐  │    │  ┌──────────────────────────────────────┐  │
  │  │ Pod: order-service-7f9b      │  │    │  │ Pod: payment-service-4c2d            │  │
  │  │  [Pause] + [order-service]   │  │    │  │  [Pause] + [payment-service]         │  │
  │  └──────────────────────────────┘  │    │  └──────────────────────────────────────┘  │
  └────────────────────────────────────┘    └────────────────────────────────────────────┘
```

- **Control Plane:**
  - `kube-apiserver`: Single front door (REST + Watch streams) validating RBAC, admission webhooks, and persisting objects to `etcd`.
  - `etcd`: Raft-based distributed key-value store—the single source of truth for cluster state.
  - `kube-scheduler`: Watches unscheduled (`Pending`) Pods and assigns them to Nodes via filtering (taints/tolerations, affinity, sufficient `requests.cpu/memory`) and scoring (bin-packing vs AZ spread).
  - `kube-controller-manager`: Runs reconciliation loops (`Deployment` → `ReplicaSet` → `Pod` count; `EndpointSlice` updates).
- **Worker Nodes:**
  - `kubelet`: Node agent that receives PodSpecs from the API server, pulls images via `containerd`, mounts ConfigMaps/Secrets/CSI volumes, runs **probes**, and reports Pod status.
  - `kube-proxy`: Watches `Service` + `EndpointSlice` objects and programs Linux `iptables` / `IPVS` (or CNI eBPF like Cilium) so traffic to a Service's virtual IP (`ClusterIP`) load-balances across healthy Pod IPs.

---

### 2.4 Workloads, Networking & Config Primitives

- **`Pod`:** Smallest deployable unit; one or more containers sharing a single **network namespace** (`localhost`, 1 Pod IP via the hidden `Pause` container) and optional shared volumes. Never create bare Pods directly—use a `Deployment`.
- **`Deployment` & `ReplicaSet`:** `Deployment` manages rolling updates and rollbacks by orchestrating immutable `ReplicaSet` revisions (e.g., scaling up `RS-v2` while scaling down `RS-v1`).
- **`Service` (`ClusterIP`, `NodePort`, `LoadBalancer`):** Pods are mortal and their IPs change on every restart. A `Service` provides a stable DNS name (`order-service.prod.svc.cluster.local`) and virtual IP backed by a dynamic `EndpointSlice` of **Ready** Pods:
  - `ClusterIP` (default): Internal cluster-only virtual IP.
  - `NodePort`: Opens a high port (`30000–32767`) on *every* worker node forwarding to the Service. Rarely exposed directly in prod.
  - `LoadBalancer`: Provisions an external AWS NLB/CLB pointing to NodePorts (or directly to Pod IPs via AWS Load Balancer Controller `ip` target mode).
- **`Ingress` (and Gateway API):** L7 HTTP/HTTPS router (host/path rules, TLS termination). On EKS, the **AWS Load Balancer Controller** translates `Ingress` into a single shared **AWS ALB** routing `/api/v1/orders` → `order-service` Pods and `/api/v1/payments` → `payment-service` Pods. *(Kubernetes **Gateway API** is the modern successor to `Ingress`, separating infra Gateways from app `HTTPRoute`s with native traffic splitting.)*
- **`ConfigMap` & `Secret`:**
  - `ConfigMap`: Non-sensitive config (`SPRING_PROFILES_ACTIVE=prod`).
  - `Secret`: Base64-encoded (not encrypted in transit/RAM—enable `etcd` KMS encryption at rest on EKS, or better yet, sync from **AWS Secrets Manager** via **External Secrets Operator** or **Secrets Store CSI Driver**).
  - **Mount nuance:** Mounting a ConfigMap/Secret as a **volume file** updates automatically in ~60s (`kubelet` sync) if the app supports reload (`@RefreshScope`/Spring Cloud Kubernetes), whereas **environment variables** require a Pod restart to pick up changes.

---

### 2.5 Probes: Startup, Readiness & Liveness

Spring Boot 3.4 Actuator exposes dedicated probe endpoints when `management.endpoint.health.probes.enabled=true` (automatically enabled on Kubernetes!):
- `/actuator/health/liveness` (`LivenessStateHealthIndicator`)
- `/actuator/health/readiness` (`ReadinessStateHealthIndicator`)

| Probe | Purpose | On Failure | Spring Boot Wiring |
|-------|---------|------------|--------------------|
| **`startupProbe`** | Protects slow-booting JVM apps during initial startup | Kills & restarts container only after `failureThreshold × periodSeconds` (e.g., 12 × 5s = 60s) | `/actuator/health/liveness` (disables liveness/readiness until it passes once!) |
| **`readinessProbe`** | Decides if Pod can receive traffic *now* | Removes Pod IP from `EndpointSlice` / ALB Target Group (does **NOT** restart Pod) | `/actuator/health/readiness` (can include critical warm-up or DB pool check) |
| **`livenessProbe`** | Detects deadlocked/broken JVM that cannot recover | **`kubelet` kills (SIGTERM/SIGKILL) and restarts the container** | `/actuator/health/liveness` (**JVM internal state ONLY** — never DB/Redis!) |

---

### 2.6 `requests` vs. `limits`, QoS Classes & CPU Throttling

- **`requests` (Scheduling guarantee):** `kube-scheduler` reserves this CPU/memory on a node. Pod is guaranteed *at least* this CPU share under contention.
- **`limits` (Hard cgroup ceiling):**
  - **Memory (`limits.memory`):** Non-compressible! Exceeding it triggers Linux kernel **`OOMKilled` (exit code 137)** immediately. **Best practice:** Set `requests.memory == limits.memory` for Java services so the JVM never gets evicted mid-load due to node memory overcommit.
  - **CPU (`limits.cpu`):** Compressible! Enforced via Linux **CFS (Completely Fair Scheduler) quota** in 100ms periods (`1000m` = 100ms CPU time per 100ms wall-clock). If `order-service` uses 4 threads for 25ms (`4 × 25ms = 100ms`) at the start of a 100ms window (e.g., JIT compilation or Jackson parsing), the kernel **freezes the entire JVM for the remaining 75ms**! This causes unexplained p99 latency spikes even when average CPU looks like 30%.

**Pod QoS (Quality of Service) Classes (Eviction Order when Node runs out of RAM):**
1. **`Guaranteed`** *(Safest — last to be evicted)*: Every container sets `requests == limits` for both CPU and Memory (or at least Memory if CPU limits are intentionally omitted—Wait: strictly speaking, K8s assigns `Guaranteed` *only* when both CPU and Memory have `requests == limits`; omitting CPU limits drops QoS to `Burstable`).
2. **`Burstable`**: `requests < limits` or only `requests` set.
3. **`BestEffort`** *(First killed)*: Neither `requests` nor `limits` set. Never run prod workloads as `BestEffort`.

---

### 2.7 HPA, PDB & Graceful Shutdown (`preStop` + `SIGTERM`)

#### HorizontalPodAutoscaler (HPA) & PodDisruptionBudget (PDB)
- **HPA:** Periodically queries `metrics-server` (CPU/Memory) or custom Prometheus Adapter / KEDA metrics (e.g., SQS queue depth for `payment-service`!) and adjusts `Deployment.spec.replicas` between `minReplicas` and `maxReplicas`. Configure `scaleDown.stabilizationWindowSeconds: 300` to prevent thrashing.
- **PDB (`minAvailable` or `maxUnavailable`):** Protects availability during **voluntary disruptions** (EKS node group rolling upgrades, Karpenter consolidation, `kubectl drain`). Setting `minAvailable: 2` on a 3-replica `order-service` guarantees K8s drains at most 1 Pod at a time and waits for it to become `Ready` on a new node before draining the next.

#### Graceful Shutdown Race Condition (Why 502s Happen During Deploys)

```text
  T=0ms: K8s initiates Pod termination (Rolling Update / Scale-in)
    ├── (Async Path A) Control Plane removes Pod IP from EndpointSlice
    │                    ──► kube-proxy (all nodes) / AWS ALB Target Group updates (takes 1–5s!)
    │
    └── (Async Path B) kubelet runs preStop hook BEFORE sending SIGTERM
                         [preStop: sleep 10]  ──► Pod stays UP & keeps draining in-flight + late-arriving traffic!
                              │
  T=10s: kubelet sends SIGTERM to PID 1 (Java)
    └── Spring Boot (server.shutdown=graceful):
          • Stops accepting new connections
          • Finishes active HTTP requests / SQS polls (up to 30s)
          • Closes HikariCP pool cleanly & exits 0
```

Without a **`preStop: sleep 10`**, `kubelet` sends `SIGTERM` at `T=0ms` while `kube-proxy` and the AWS ALB still route new requests to that Pod IP for 1–5 seconds—resulting in `502 Bad Gateway` / `Connection Refused` errors on every deployment!

---

## 3. Practical Code / Config Examples

### 3.1 Multi-Stage `Dockerfile` (Docker 27 + Spring Boot 3.4 Layered JAR + Distroless)

```dockerfile
# ---------- Stage 1: Extract Spring Boot Layered JAR ----------
FROM eclipse-temurin:21-jre-jammy AS builder
WORKDIR /workspace
ARG JAR_FILE=target/order-service-*.jar
COPY ${JAR_FILE} app.jar
# Extract layers: dependencies, spring-boot-loader, snapshot-dependencies, application
RUN java -Djarmode=tools -jar app.jar extract --layers --destination extracted

# ---------- Stage 2: Minimal Non-Root Distroless Runtime ----------
FROM gcr.io/distroless/java21-debian12:nonroot
WORKDIR /app

# Copy layers from least-changed to most-changed for optimal Docker layer caching
COPY --from=builder --chown=nonroot:nonroot /workspace/extracted/dependencies/ ./
COPY --from=builder --chown=nonroot:nonroot /workspace/extracted/spring-boot-loader/ ./
COPY --from=builder --chown=nonroot:nonroot /workspace/extracted/snapshot-dependencies/ ./
COPY --from=builder --chown=nonroot:nonroot /workspace/extracted/application/ ./

# Explicit non-root UID (matches Distroless 'nonroot' = 65532)
USER 65532:65532
EXPOSE 8080

# JVM container ergonomics: 75% of K8s limits.memory, exit immediately on OOM
ENTRYPOINT ["java", \
  "-XX:InitialRAMPercentage=75.0", \
  "-XX:MaxRAMPercentage=75.0", \
  "-XX:+ExitOnOutOfMemoryError", \
  "-Djava.security.egd=file:/dev/./urandom", \
  "-jar", "app.jar"]
```

### 3.2 Spring Boot 3.4 `application.yml` (Probes, Virtual Threads & Graceful Shutdown)

```yaml
server:
  port: 8080
  shutdown: graceful                    # Stop new requests on SIGTERM, finish in-flight

spring:
  application:
    name: order-service
  threads:
    virtual:
      enabled: true                     # Java 21 virtual threads -> minimal native stack RAM
  lifecycle:
    timeout-per-shutdown-phase: 30s     # Must be < K8s (terminationGracePeriodSeconds - preStop)

management:
  server:
    port: 8081                          # Isolate Actuator/Prometheus from public ALB port 8080
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  endpoint:
    health:
      probes:
        enabled: true                   # Exposes /actuator/health/{liveness,readiness}
      group:
        readiness:
          include: readinessState,db,redis # Check RDS & Redis before accepting traffic
        liveness:
          include: livenessState        # NEVER include db/redis in liveness!
```

### 3.3 Kubernetes 1.31 Manifests (`Deployment`, `Service`, `PDB`, `HPA`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: prod
spec:
  replicas: 3
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0                 # Never drop below 3 ready pods during deploy
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      serviceAccountName: order-service-sa # Bound to AWS IAM Role via EKS IRSA / Pod Identity
      terminationGracePeriodSeconds: 45 # preStop (10s) + Spring graceful (30s) + 5s buffer
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: order-service
      securityContext:
        runAsNonRoot: true
        runAsUser: 65532
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: order-service
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/order-service:a1b2c3d
          ports:
            - name: http
              containerPort: 8080
            - name: management
              containerPort: 8081
          envFrom:
            - configMapRef:
                name: order-service-config
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: order-service-db-secret
                  key: password
          resources:
            requests:
              cpu: "500m"
              memory: "1024Mi"
            limits:
              cpu: "1000m"              # Or omit CPU limit if latency-critical & node-isolated
              memory: "1024Mi"          # requests == limits prevents memory eviction surprises
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: tmp-dir             # Tomcat / Spring temp files need writable /tmp
              mountPath: /tmp
          startupProbe:
            httpGet:
              path: /actuator/health/liveness
              port: management
            failureThreshold: 12        # Up to 60s cold boot before liveness starts
            periodSeconds: 5
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: management
            periodSeconds: 5
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: management
            periodSeconds: 10
            failureThreshold: 3
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 10"] # Note: Distroless has no sh! Use /bin/sleep or built-in binary/sidecar, OR use a minimal sleep binary / Spring Boot 3.4 or sleep via busybox-static
      volumes:
        - name: tmp-dir
          emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: order-service
  namespace: prod
spec:
  type: ClusterIP
  selector:
    app: order-service
  ports:
    - name: http
      port: 80
      targetPort: http
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: order-service-pdb
  namespace: prod
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: order-service
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-service-hpa
  namespace: prod
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-service
  minReplicas: 3
  maxReplicas: 15
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

*(Note on `preStop` with Distroless: Since Distroless has **no `/bin/sh`**, `command: ["sh", "-c", "sleep 10"]` fails on Distroless! Either copy a tiny static `/sleep` binary in the Dockerfile, use `distroless:debug` in staging only, or use a Kubernetes 1.31 `sleep` lifecycle action (`lifecycle.preStop.sleep.seconds: 10` — GA/Beta via PodLifecycleSleepAction in K8s 1.30+!).)*

---

## 4. Trade-offs & Comparisons

### 4.1 Container Base Image Comparison (Java 21)

| Criterion | Distroless (`nonroot`) | Alpine (`musl`) | Standard Debian/Ubuntu JRE |
|-----------|------------------------|-----------------|----------------------------|
| **Image Size** | ~200 MB | ~160 MB | ~300–450 MB |
| **CVE / Attack Surface** | Minimal (no shell, no `apt`) | Low | High (OS utils, package manager) |
| **glibc Compatibility** | Native (`debian12` glibc) | `musl` (occasional JNI/DNS edge cases) | Native glibc |
| **Live Debugging (`kubectl exec`)** | Needs ephemeral debug container (`kubectl debug`) | Has `sh` | Full shell |
| **Best For** | **Production Java/Spring microservices** | Size-constrained builds without JNI quirks | Legacy apps needing OS packages |

### 4.2 Kubernetes Networking: `ClusterIP` vs. `NodePort` vs. `LoadBalancer` vs. `Ingress`

| Object | Layer | Scope | AWS EKS Implementation | Use Case |
|--------|-------|-------|------------------------|----------|
| **`ClusterIP`** | L4 | In-cluster only | `kube-proxy` / eBPF virtual IP | `order-service` calling internal `inventory-service` |
| **`NodePort`** | L4 | Node IP : `30000–32767` | Opens port on every EC2 worker | Underlying building block for LoadBalancer |
| **`LoadBalancer`** | L4 | External internet / VPC | Provisions dedicated AWS NLB/CLB | TCP/gRPC/mTLS services needing dedicated IP |
| **`Ingress` / Gateway API** | L7 | External HTTP/HTTPS | Single shared **AWS ALB** (host/path routing) | Routing `/orders/*` & `/payments/*` with WAF/TLS |

---

## 5. ⚠️ Gotchas & Production Traps

> **⚠️ Gotcha 1 — Including RDS/Redis/Kafka in `livenessProbe` Causes Cascading Outages:**  
> If RDS blips for 10 seconds and `livenessProbe` checks `db`, Kubernetes **restarts every `order-service` Pod simultaneously**. When RDS recovers, 30 cold JVMs boot at once, flood RDS with HikariCP connection storms + Hibernate initialization, and crash RDS again. **Rule:** `readinessProbe` checks external dependencies (so traffic stops), `livenessProbe` checks *only* JVM liveness (`/actuator/health/liveness`).

> **⚠️ Gotcha 2 — `readOnlyRootFilesystem: true` Crashes Embedded Tomcat / Logback:**  
> Hardening Pod security with `readOnlyRootFilesystem: true` breaks Spring Boot's embedded Tomcat work dir (`/tmp`) unless you mount an `emptyDir` at `/tmp`. Also watch out for Distroless missing `/bin/sh` when writing `preStop: exec: ["sh", "-c", "sleep 10"]`—use K8s 1.30+ native `preStop: sleep: seconds: 10` or a static binary!

> **⚠️ Gotcha 3 — CPU `limits` + Multi-Threaded JVM = Unexplained p99 Spikes:**  
> A Java 21 app with `limits.cpu: 500m` (50ms per 100ms period) running 8 GC/JIT/HTTP threads burns 50ms of CPU time in just **6.25ms of wall-clock time**, then gets CFS-throttled for the next **93.75ms**. Monitor `container_cpu_cfs_throttled_periods_total`; many production EKS teams set `requests.cpu` accurately and **omit `limits.cpu`** (relying on node-level CPU shares + memory limits) for latency-sensitive APIs.

> **⚠️ Gotcha 4 — PID 1 Zombie Processes & Signal Masking:**  
> Always use **exec form** `ENTRYPOINT ["java", ...]` instead of shell form `ENTRYPOINT java ...`. Shell form spawns `/bin/sh` as PID 1, which may not forward `SIGTERM` to the Java child process—causing K8s to wait the full `terminationGracePeriodSeconds` and send `SIGKILL` (abruptly dropping in-flight DB transactions!).

---

## 6. 🎯 Interview Tips (14 YoE Framing)

> **🎯 Interview Tip — Explaining Container Memory Sizing:**  
> *"We never set a fixed `-Xmx` in the Dockerfile. In Kubernetes with `cgroup v2`, we set `requests.memory == limits.memory` to avoid node overcommit evictions, use `-XX:MaxRAMPercentage=75.0` so the JVM leaves 25% headroom for Metaspace, Direct Buffers, and native stacks, and enable Java 21 Virtual Threads so we don't burn 200 MB+ on idle platform thread stacks."*

> **🎯 Interview Tip — Explaining Zero-Downtime Pod Termination:**  
> *"Sending `SIGTERM` immediately on Pod deletion creates a race condition because `EndpointSlice` updates to `kube-proxy` and the AWS ALB Target Group are asynchronous. We pair a `preStop` sleep hook—keeping the Pod ready to serve late-arriving packets for ~10 seconds—with `server.shutdown=graceful` in Spring Boot 3.4 so in-flight checkout requests finish cleanly before HikariCP closes."*

> **🎯 Interview Tip — CF to EKS Migration Perspective:**  
> *"Moving `order-service` from Cloud Foundry to EKS meant explicitly replacing CF's hidden ergonomics: Paketo/layered Dockerfiles replaced Staging/Droplets, `-XX:MaxRAMPercentage` replaced the Java Buildpack Memory Calculator, External Secrets + IRSA replaced `VCAP_SERVICES`, and Ingress/ALB + `preStop` hooks replaced GoRouter's route emitter."*
