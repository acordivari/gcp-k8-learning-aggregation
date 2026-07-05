# Most Important Insights — an emphasis-derived index

*Aggregated from the Roam study notes on Kubernetes, Google Cloud, Docker, and Python.*

This index is not a summary of everything in the notes. It surfaces the ideas **you
kept coming back to** — the ones you rewrote from scratch multiple times, put in ALL
CAPS, wrapped in `**bold**`/`__underline__`, or hammered with `!!!`. Each entry notes
the *emphasis signal* that flagged it, so this reads as a map of your own attention.

Ranking is by how hard you leaned on each idea, not by textbook importance.

---

## Tier 1 — You drilled these until they stuck

### 1. Networks are global; subnets are regional
> **Emphasis signal:** stated and bolded across at least four entries (Feb 23, Mar 3, Mar 9, Mar 10). One note ends with the all-caps verdict: *"NETWORKS DO THE SEPARATING, NOT REGIONS OR ZONES."*

- A VPC network has **global** scope; its subnets live in a single region but **span the
  zones** of that region.
- Two VMs in different zones can sit on the **same subnet** → one firewall rule covers
  both. *More availability without more security complexity.*
- Isolation comes from the **network boundary**, not geography. VMs in different networks
  must talk over external IP (or VPC Peering / VPN) even when they share a region.

### 2. Cloud Storage is object storage — not a file system, not block storage
> **Emphasis signal:** the single most-repeated topic. You wrote the same Cloud Storage primer essentially verbatim **four times** (`a.md`, `Cloud storage continued!.md`, Feb 23, Mar 24). When you re-teach yourself the same thing four times, it mattered.

- Object storage = "here's an arbitrary bag of bytes, address it by a **unique key**"
  (keys are often URLs). Buckets hold objects; **objects are immutable** — you don't edit
  in place, you write a new version.
- **Always encrypted server-side (free); in-transit encryption via HTTPS by default.**
- Access: IAM roles inherited **project → bucket → object**; ACLs (scope + permission)
  for finer control; **Signed URLs** for time-boxed access without a Google account.
- **Object Versioning off = new overwrites old, permanently.** Turn it on to keep history.
- Lifecycle policies auto-delete/transition by age or version count.
- **Four classes:** Standard / Multi-regional / Regional (hot) → **Nearline** (≤ ~monthly
  access) → **Coldline** (≤ ~yearly) → **Archive**. Colder = cheaper storage, higher
  access cost + minimum storage duration.

### 3. "Nodes are usually VMs"
> **Emphasis signal:** you literally wrote *"nodes are usually VMS! nodes are usually VMS! nodes are usually VMS!"* — three times in one line (Feb 28).

- In Kubernetes a **node = a computing instance**. In GKE, nodes are **Compute Engine
  VMs**. You can see them with `gcloud compute instances list`.
- This is the bridge idea: everything abstract in K8s (pods, deployments, services)
  ultimately schedules onto ordinary GCP VMs you can inspect and reason about.

### 4. The IAM resource hierarchy and how policy flows through it
> **Emphasis signal:** re-derived across Feb 15, Mar 13, Mar 22, each time with the hierarchy diagrammed and the inheritance rule bolded.

- **Organization → Folders → Projects → Resources.** Each resource has **exactly one
  parent.** Policies set high are **inherited** by everything below.
- **A child policy cannot restrict access granted by a parent** — the **more generous
  policy wins.** (Design accordingly.)
- IAM answers three things: **who / can do what / on which resource.**
- Three role kinds: **Basic/Primitive** (broad: owner, editor, viewer) → **Predefined**
  (per-service, e.g. `InstanceAdmin`) → **Custom** (project/org level only, not folders).
- Permissions read as **`service.resource.verb`** (e.g. `compute.instances.start`).
- **Least privilege** is the recurring refrain: always pick the smallest scope that works.

### 5. No traffic flows without a matching firewall rule — and rules are stateful
> **Emphasis signal:** all-caps *"NO TRAFFIC WILL FLOW WITHOUT MATCHING A FIREWALL RULE"* (Mar 9).

- Firewall rules are defined on the **network** but enforced at the **instance** level.
- **Stateful:** once a connection is allowed, return traffic is automatically allowed
  (bidirectional after session establishment).
- Defaults matter: with rules deleted there is an **implied allow-all egress** and an
  **implied deny-all ingress.**
- Rules can target **network tags**, so "allow 80/443 to anything tagged `web`" works
  regardless of IP.

---

## Tier 2 — Repeatedly flagged as "remember this"

### 6. Persistent vs ephemeral storage on a VM
- **Persistent disks** (standard HDD / SSD) are network-attached, **survive VM
  termination**, are bootable, snapshottable, resizable while attached.
- **Local SSD** = physically attached, very high IOPS, **but data is gone when the
  instance stops/deletes.** RAM disk (tmpfs) is fastest and most ephemeral.
- **You can grow disks but never shrink them** — you flagged this with `!!!` (Mar 11).
- To keep a boot disk after deleting the VM, **disable "delete boot disk when instance is
  deleted."**

### 7. Some VM properties are locked at creation
> **Emphasis signal:** *"I can't change the machine type, the CPU platform, or the zone after a VM is created!!!"* (Mar 10).

- Machine type, CPU platform, zone, and **preemptible-or-not** are all set **at creation
  time only.**
- **Preemptible VMs** are cheap but can be terminated anytime — only use them for work
  that **can be stopped and restarted** (batch jobs, Dataproc workers).

### 8. Prefer internal IPs; reach private VMs safely
- **Security best practice: assign internal IPs only whenever possible.**
- **Cloud NAT** lets private (no external IP) instances reach the internet for
  updates/patches — but offers **no inbound NAT** (outside hosts can't reach them).
- **Private Google Access ≠ Cloud NAT** — the former reaches Google APIs, the latter
  reaches the general internet.
- Use **IAP tunnels** to SSH into private VMs without bastion hosts (IAP source range
  `35.235.240.0/20`).

### 9. Declarative beats imperative in Kubernetes
> **Emphasis signal:** *"The real strength of k8s comes from working in a declarative manner"* (Feb 28); `expose`/`scale` explicitly labeled as imperative "learn/test" commands only.

- Imperative (`kubectl run/expose/scale`) is for learning. **Production is declarative:**
  describe desired state in YAML, `kubectl apply`, let K8s reconcile.
- **The config files become the management tool** — to change the system, edit the file
  and re-apply.

### 10. The Service abstraction is what makes ephemeral pods usable
- Pods are **ephemeral** and get a **new IP every time** they're recreated.
- A **Service groups pods behind one stable IP + DNS name** and load-balances across them,
  so callers never track individual pod IPs. *This decoupling is the whole point.*
- Service types: **ClusterIP** (default, in-cluster only) → **NodePort** → **LoadBalancer**
  (external, cloud LB). For global HTTP(S) LB, use an **Ingress** object.

---

## Tier 3 — Decision rules you wrote down to stop second-guessing

### 11. Which database?
- **Cloud SQL** — managed MySQL/Postgres; scales **vertically** + read replicas
  horizontally; relational + ACID transactions.
- **Cloud Spanner** — when you've outgrown Cloud SQL and need **horizontal scale + global
  + transactional consistency.**
- **Bigtable** — NoSQL wide-column; **single lookup key**, time-series, huge throughput;
  HBase API; powers Search/Maps/Gmail. *Narrow queries; not for analytics reporting.*
- **BigQuery** — serverless SQL analytics over massive data; **separates storage from
  compute** (pay separately). *Broad-range queries.* (Bigtable = narrow, BigQuery = broad.)
- **Firestore/Datastore** — NoSQL document, App Engine integration, SQL-like queries +
  multi-row transactions.
- **Memorystore** — managed Redis.

### 12. Which load balancer?
- **Global** (users worldwide): HTTP(S), SSL proxy, TCP proxy — built on Google Front Ends.
- **Regional** (one region): Internal LB (Andromeda) and Network LB (Maglev).
- Health-check probe ranges to allow in firewall: **`130.211.0.0/22`** and
  **`35.191.0.0/16`.**

### 13. Which big-data / processing service?
- **Dataproc** — managed Hadoop/Spark/Hive/Pig; **ephemeral, job-scoped clusters**
  (spins up in ~90s, bills per second, delete when done).
- **Dataflow** — Apache Beam; **one model for batch + stream**, no cluster to size;
  **natural pairing with Pub/Sub** for real-time.
- **Pub/Sub** — messaging for **decoupling**; **at-least-once** delivery (dedupe on your
  side); scales to millions of msgs/sec.

### 14. Which compute service? (IaaS → PaaS → serverless)
- **Compute Engine** (IaaS): raw VMs, pay for what you **allocate.**
- **App Engine** (PaaS): hand over code, it scales; **Standard** (sandboxed, Google
  runtimes, can scale to zero-cost) vs **Flexible** (your Docker container on VMs).
- **GKE**: containers with IaaS flexibility + PaaS scaling — "virtualize the OS, not the
  hardware."
- **Cloud Run**: stateless containers that serve HTTP/events.
- **Cloud Functions**: event-driven single-purpose functions, billed per 100 ms, has a
  perpetual free tier.

---

## Tier 4 — Container & Docker fundamentals you locked in early

### 15. Containers virtualize the OS, not the hardware
- A container is code + dependencies + runtime in an isolated box; **starts as fast as a
  process** (vs booting a whole guest OS). This is the VM-vs-container payoff.
- Motivation you kept returning to: **reproducibility** — "same behavior regardless of who
  runs it or where."

### 16. Images are read-only, layered, and order-sensitive
- Each Dockerfile instruction adds a **layer = diff from the layer before it.**
- **Order layers least-likely-to-change → most-likely-to-change** so caches stay warm.
- **Images are read-only** — rebuild to see changes.
- **Multi-stage builds:** don't ship your build tools — they bloat the image and widen the
  attack surface. Build in one stage, copy only the artifact into the runtime image.

---

## Kubernetes control-plane cheat sheet (you mapped this out in full)

| Component | Role |
|---|---|
| **kube-apiserver** | Front end of the control plane; the thing `kubectl` talks to; authn/authz + admission. Scales horizontally. |
| **etcd** | Consistent, highly-available key-value store; the cluster's source of truth. You never touch it directly. |
| **kube-scheduler** | Assigns unscheduled pods to nodes (writes the node name into the pod); honors affinity/anti-affinity, resource + policy constraints. Doesn't launch pods. |
| **kube-controller-manager** | Runs reconciliation loops (node, replication, endpoint, service-account controllers) to drive current state → desired state. |
| **cloud-controller-manager** | Cloud-provider-specific control logic (LBs, routes, node lifecycle). |
| **kubelet** | Per-node agent; ensures a pod's containers are running & healthy via the container runtime. |
| **kube-proxy** | Per-node network rules (via Linux iptables) implementing the Service concept. |
| **container runtime** | Launches containers (Docker/containerd/CRI-O — need not be Docker). |

**Controller objects:** Deployment (→ ReplicaSet → Pods; rolling updates), StatefulSet
(stable identity + persistent disk), DaemonSet (a pod on every/selected node — e.g. a log
agent), Job/CronJob (run-to-completion / scheduled).

**Namespaces:** `default`, `kube-system`, `kube-public`. Apply namespaces at the
**command line, not baked into YAML**, so manifests stay reusable.

---

## Smaller things you starred along the way

- **Zone = a single failure domain within a region.** Spread across zones for fault
  tolerance; across regions for global reach + region-outage protection. Intra-region
  round trip < ~5 ms.
- **Labels ≠ Tags.** Labels = key/value organization + billing, on many resources. Tags =
  instances only, mainly for **firewall/networking** rules. (Labels don't drive metrics.)
- **Snapshots are multi-tool:** backup, migrate between zones, change disk type, and resize.
- **Deployment Manager** uses YAML + Python + **Jinja2**; **Terraform** is declarative with
  **incremental execution plans** (and its configs are shareable/versioned like code).
- **GKE regional clusters** = HA across three zones, each with a control plane; **zonal ⇄
  regional conversion is not allowed after creation.**
- **Persistent env vars trick** you used repeatedly:
  `echo VAR=$VAR >> ~/.profile` then `source ~/.profile`.
- **`gcloud`, `gsutil`, `bq`** are the three CLIs; **BOTO file** configures `gsutil`.

---

*Companion document: [`k8s-gcp-field-guide.md`](./k8s-gcp-field-guide.md) turns these
insights into a working field guide.*
