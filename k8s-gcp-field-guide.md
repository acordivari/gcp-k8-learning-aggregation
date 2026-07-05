# The Kubernetes & GCP Field Guide

*A practitioner's field guide, in the spirit of a "field guide" reference: not exhaustive
docs, but the mental models, the "when do I reach for X vs Y" decisions, the commands you
actually type, and the gotchas that bite. Distilled from hands-on study notes and
organized for lookup under pressure.*

> **On scope:** this guide covers GCP's core compute/storage/network/data surface and
> Kubernetes/GKE. It assumes you're comfortable with a terminal. It's opinionated where
> the notes were opinionated. See [`INSIGHTS.md`](./INSIGHTS.md) for the ranked "what
> mattered most" companion.

---

## 0. How to read this guide

Each chapter follows the same shape:

- **Mental model** — the one-sentence way to think about it.
- **What it actually is** — the concrete mechanics.
- **When to reach for it** — decision rules.
- **Field commands** — what you type.
- **Gotchas** — the things that cost you an afternoon.

Jump to what you need:

1. [Orientation: how GCP is laid out](#1-orientation-how-gcp-is-laid-out)
2. [Identity & access (IAM)](#2-identity--access-iam)
3. [Networking: VPC, subnets, firewalls](#3-networking-vpc-subnets-firewalls)
4. [Compute Engine: VMs & disks](#4-compute-engine-vms--disks)
5. [Choosing a compute service](#5-choosing-a-compute-service)
6. [Containers & Docker](#6-containers--docker)
7. [Kubernetes: the model](#7-kubernetes-the-model)
8. [GKE: Kubernetes on Google](#8-gke-kubernetes-on-google)
9. [Storage & databases](#9-storage--databases)
10. [Data & analytics](#10-data--analytics)
11. [Load balancing](#11-load-balancing)
12. [Operations: IaC, CI/CD, observability](#12-operations-iac-cicd-observability)
13. [Field recipes](#13-field-recipes)
14. [Gotcha index](#14-gotcha-index)

---

## 1. Orientation: how GCP is laid out

**Mental model:** *Geography is for latency and failure isolation. The resource hierarchy
is for ownership and policy. Don't confuse the two.*

**Two independent axes:**

- **Physical:** **Region** (a geographic area) → **Zone** (a single failure domain inside
  a region; typically three per region). Intra-region round-trip is < ~5 ms.
- **Logical:** **Organization → Folder → Project → Resource.** This is where billing,
  quotas, and IAM policy live.

**When to reach for what:**

- Spread across **zones** → survive a hardware/rack/zone failure.
- Spread across **regions** → survive a whole-region outage and serve users closer to home.
- Group projects into **folders** → delegate admin per department/team/environment.

**Gotchas:**

- To use folders you need an **Organization node** at the top (comes with Cloud Identity /
  Workspace).
- Project **IDs are immutable**; project **names** are yours to change.
- **Quotas** come in two flavors: *rate* quotas (reset over time) and *allocation* quotas
  (how many resources you may hold). Default is **5 VPC networks per project**.

---

## 2. Identity & access (IAM)

**Mental model:** *Every access question is "**who** can do **what** on **which
resource**." Everything else is detail.*

**What it actually is:**

- **Who** = a member: Google account, Google group, **service account**, Workspace/Cloud
  Identity domain.
- **What** = a **role**, which is a *bundle of permissions* (you rarely grant single
  permissions). Permissions read as `service.resource.verb`, e.g.
  `compute.instances.start`.
- **Which resource** = anything in the hierarchy.

**Role tiers (coarse → fine):**

| Tier | Scope | Use it when |
|---|---|---|
| **Basic/Primitive** (owner/editor/viewer) | Whole project, all services | Prototyping only — too broad for prod |
| **Predefined** (e.g. `roles/compute.instanceAdmin`) | One service | Default choice — service-scoped, curated |
| **Custom** | Project or org (not folder) | You need a specific verb set nothing predefined matches |

**Policy inheritance — the rule that catches people:**

- Policies set on a parent are **inherited** by all children.
- **A child can never take away access a parent granted.** When two policies disagree, the
  **more generous one wins.** Design top-down with that in mind.

**Service accounts** (for code, not people):

- Identified by an email. Attach one to a VM so an app can authenticate **without embedded
  secret keys** — the app pulls credentials from the account.
- Service accounts are themselves resources → they have their own IAM policies.
- Split components into **separate service accounts** so a compromised/miscoded component
  has minimal blast radius.

**Field commands:**

```bash
gcloud auth list                       # who am I acting as
gcloud config list project             # current project
gcloud projects get-iam-policy PROJECT  # dump the policy
gcloud projects add-iam-policy-binding PROJECT \
  --member="serviceAccount:sa@PROJECT.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
gcloud auth activate-service-account --key-file credentials.json
```

**Gotchas:**

- **Least privilege** is the whole game: pick the smallest scope that does the job.
- You **cannot use IAM to create users/groups** — that's Cloud Identity / Workspace.
- Audit **group** membership, not individuals, and use **Cloud Audit Logs**.

---

## 3. Networking: VPC, subnets, firewalls

**Mental model:** ***Networks are global; subnets are regional. Networks do the
separating — not regions, not zones.*** (If you internalize one sentence about GCP
networking, this is it.)

**The objects:**

- **VPC network** — global scope. Isolation boundary. Three modes:
  - **Default** — auto-created with a subnet per region + permissive firewall rules.
  - **Auto** — one subnet per region from a predefined `10.128.0.0/9` range.
  - **Custom** — you define every subnet/range (recommended for production). Auto→custom
    is a **one-way** conversion.
- **Subnet** — regional; **spans all zones** in its region. Just a range of IPs.
- **Route** — matches packets by destination IP; may target all instances or tagged ones.
- **Firewall rule** — defined on the network, enforced per instance.

**IP facts worth memorizing:**

- Every subnet reserves **four IPs** in its primary range (network, gateway, and the last
  two — including broadcast).
- You can **grow** a subnet's range with no downtime (prefix length must get *smaller*),
  but **never shrink** it.
- **Internal IPs** come via DHCP and resolve through an internal DNS
  (`host.zone.c.PROJECT.internal`). **External IPs** are ephemeral (from a pool) or static
  (reserved). A **reserved-but-unused** static IP is billed at a *higher* rate than one in
  use.

**Firewall rules — the load-bearing gotcha:**

- ***No traffic flows without a matching rule.***
- Rules are **stateful** — allow a connection and the return path is automatically allowed.
- With rules removed there's an **implied allow-all egress** and **implied deny-all
  ingress**.
- Compose with `direction, source/destination, protocol:port, action, priority`, and
  target by **network tag** (e.g. allow `tcp:80,443` to anything tagged `web`).

**Connecting networks (choose by need):**

| Need | Reach for |
|---|---|
| VMs in two of *your* projects talk privately | **VPC Peering** |
| Full IAM control over cross-project network use | **Shared VPC** |
| On-prem ↔ GCP over the internet, encrypted, low volume | **Cloud VPN** (IPSec; add **Cloud Router** for dynamic BGP routes) |
| On-prem ↔ GCP, private, high bandwidth, SLA-backed | **Dedicated Interconnect** (10 Gbps/link, up to 99.99% SLA) |
| Same but via a partner | **Partner Interconnect** |
| Reach Google/Workspace/YouTube, not general VPC | **Direct / Carrier Peering** (no SLA) |

**Reaching private VMs:**

- **Cloud NAT** → outbound internet for VMs with no external IP. **No inbound NAT.**
- **Private Google Access** → reach Google APIs from a no-external-IP VM (**different** from
  Cloud NAT).
- **IAP tunnel** → SSH/RDP to private VMs without a bastion (allow source `35.235.240.0/20`).

**Field commands:**

```bash
gcloud compute networks create privatenet --subnet-mode=custom
gcloud compute networks subnets create privatesubnet-us \
  --network=privatenet --region=us-central1 --range=172.16.0.0/24
gcloud compute networks list
gcloud compute networks subnets list --sort-by=NETWORK
gcloud compute firewall-rules create privatenet-allow-icmp-ssh-rdp \
  --direction=INGRESS --priority=1000 --network=privatenet --action=ALLOW \
  --rules=icmp,tcp:22,tcp:3389 --source-ranges=0.0.0.0/0
```

**Gotchas:**

- Two VMs in **different networks** must use **external IPs** even in the same region/zone
  — though that traffic rides Google's edge, not the public internet (different
  billing/security).
- **Labels ≠ network tags.** Tags apply to instances and drive firewall rules; labels are
  for organization/billing.

---

## 4. Compute Engine: VMs & disks

**Mental model:** *A VM is a rented computer; a persistent disk is network storage that
outlives it.*

**Machine & lifecycle:**

- Pick predefined machine types (`n1-standard-1`, …) or build a **custom** one. GPUs/TPUs
  available in many zones.
- **Locked at creation, cannot change later:** machine type, CPU platform, zone, and
  **preemptible-or-not**.
- **Preemptible VMs** — much cheaper, can be killed anytime → only for **stoppable/
  restartable** work.
- **Sustained-use discounts** apply automatically past ~25% of a month.
- Most teams **scale out (more VMs), not up (bigger VM)**; use **Managed Instance Groups**
  + **autoscaling** + a load balancer.

**Disks (fast → durable):**

| Type | Persists? | Notes |
|---|---|---|
| **RAM disk** (tmpfs) | No | Fastest, most volatile |
| **Local SSD** | **No** (gone on stop/delete) | Very high IOPS; scratch/swap; up to 8×375 GB |
| **Standard PD (HDD)** | Yes | Cheap capacity; most people start here |
| **SSD PD** | Yes | More IOPS/$; up to 64 TB/instance |

- Persistent disks are **network-attached, bootable, snapshottable, resizable while
  running**, and can be **read-only-mounted to many VMs** to share static data.
- **You can grow a disk but never shrink it.**
- To keep a boot disk after deleting its VM, **disable "delete boot disk when instance is
  deleted."**

**Snapshots are a Swiss-army knife:** backups, **migrate between zones**, **change disk
type**, and **resize**.

**Field commands:**

```bash
gcloud compute instances create my-vm --machine-type n1-standard-1 \
  --image-project debian-cloud --image-family debian-11 --subnet default
gcloud compute instances list
# make an env var permanent inside a VM:
echo MY_BUCKET=$MY_BUCKET >> ~/.profile && source ~/.profile
# cron a backup every 4 hours:
sudo crontab -e   # 0 */4 * * * /home/me/backup.sh
```

**Gotchas:**

- Deleting & recreating an instance **changes its internal IP** — but its **DNS name is
  stable**, so prefer names over IPs for VM-to-VM connections.
- Windows VMs connect via **RDP**, not SSH.

---

## 5. Choosing a compute service

**Mental model:** *Move right as you want to manage less; move left as you want more
control. The cost is always control-for-convenience.*

```
Compute Engine  →  GKE  →  App Engine  →  Cloud Run  →  Cloud Functions
   (IaaS)         (containers)  (PaaS)    (container    (event-driven
                                          serverless)    functions)
   more control ───────────────────────────────────────► less ops
```

| Service | Reach for it when | Billing |
|---|---|---|
| **Compute Engine** | You need full control of the OS/VM | Pay for **allocated** |
| **GKE** | Containerized workloads, many services, need orchestration | Pay for the node VMs |
| **App Engine Standard** | Just want to ship code; variable/unpredictable web traffic; fine with a sandbox + Google runtimes | Pay for **use**; can scale to ~free |
| **App Engine Flexible** | Same, but need your own container/language | Pay for underlying VMs |
| **Cloud Run** | Stateless containers serving HTTP/events, any language, near-zero ops | Pay per request/time |
| **Cloud Functions** | Small single-purpose event handlers (GCS/Pub-Sub/HTTP triggers) | Per 100 ms; **perpetual free tier** |

**Gotchas:**

- App Engine **Standard sandbox**: no local filesystem writes, requests **time out at 60 s**,
  no arbitrary 3rd-party binaries. Hit those limits → go **Flexible**.
- App Engine has **no "undeploy"** — you replace, not remove.

---

## 6. Containers & Docker

**Mental model:** *A container virtualizes the **OS**, not the hardware — so it starts as
fast as a process. The payoff is **reproducibility**: same behavior everywhere.*

**Images vs containers:**

- **Image** = read-only template (filesystem + runtime code). **Container** = a running
  instance of an image. One image → many containers.
- Images are **layered**: each Dockerfile instruction is a **diff from the layer before**.
  A running container adds a thin **writable layer** on top.

**Dockerfile discipline:**

```dockerfile
FROM node:14            # base layer from a public registry
WORKDIR /app
COPY package.json .     # copy manifest first...
RUN npm install         # ...so this layer caches until deps change
COPY . .                # source changes often → put it late
EXPOSE 3000
CMD ["node", "app.mjs"] # what runs when the container starts
```

- **Order layers least-likely-to-change → most-likely-to-change** to keep the cache warm.
- **Multi-stage builds:** build in one stage, copy only the artifact into a clean runtime
  image. Don't ship build tools — they bloat the image and widen the attack surface.
- Images are **read-only** → rebuild to see changes.

**Field commands:**

```bash
docker build .                     # build an image
docker run -p 3000:80 <image_id>   # publish container:host ports
docker ps            # running containers
docker ps -a         # + history
docker stop <name>
# you can use just enough of the image ID to be unique: docker run abc
```

**Gotchas:**

- `EXPOSE` documents a port; it does **not** publish it — you still need `-p host:container`.
- Linux runs Docker natively; macOS/Windows run it in a lightweight VM (Docker Desktop).

---

## 7. Kubernetes: the model

**Mental model:** *You declare the desired state; the control plane's job is to make
reality match, continuously. You describe **what**, not **how**.*

**The object ladder:**

- **Container** → runs in a **Pod** (smallest deployable unit; a running process on the
  cluster). Containers in one pod share **localhost networking** and can share volumes —
  so package multiple containers together only on a **hard dependency**.
- **Pod** → managed by a **Deployment** (a group of **replicas of the same pod**; keeps
  them running, survives node failure, does **rolling updates** via ReplicaSets).
- **Deployment** → fronted by a **Service** for stable access.

**Why Services exist:** pods are **ephemeral** and get a **new IP each time**. A **Service
groups pods behind one stable IP + DNS name** and load-balances across them, decoupling
callers from pod churn. Matching is by **label selector**.

**Service types:**

| Type | Exposure |
|---|---|
| **ClusterIP** (default) | Reachable only inside the cluster |
| **NodePort** | On each node's IP at a fixed port |
| **LoadBalancer** | External, via a cloud load balancer |
| **Ingress** (object, not a Service type) | Global HTTP(S) LB in front of Services |

**Declarative workflow:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: MyApp        # targets every pod labeled app=MyApp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 9376
```

Edit the file → `kubectl apply -f file.yaml` → the cluster reconciles. **The config file is
the management tool.** Imperative verbs (`kubectl run/expose/scale`) are for learning and
quick tests only.

**Control plane (what runs the cluster):**

| Component | Job |
|---|---|
| **kube-apiserver** | Front door; `kubectl` talks here; authn/authz + admission; scales horizontally |
| **etcd** | Consistent HA key-value store = cluster source of truth (never touched directly) |
| **kube-scheduler** | Picks a node for each unscheduled pod (honors affinity/constraints); doesn't launch it |
| **kube-controller-manager** | Reconciliation loops driving current → desired state |
| **cloud-controller-manager** | Cloud-provider-specific logic (LBs, routes, node lifecycle) |

**Node components (on every node):** **kubelet** (ensures a pod's containers run),
**kube-proxy** (Service networking via iptables), **container runtime** (Docker/containerd/
CRI-O).

**Controller objects beyond Deployment:**

- **ReplicaSet** — keeps N identical pods (usually managed *by* a Deployment, not directly).
- **StatefulSet** — stable identity + persistent per-pod disk (databases, stateful apps).
- **DaemonSet** — one pod on every (or selected) node — e.g. a logging agent like fluentd.
- **Job / CronJob** — run-to-completion / scheduled tasks.

**Namespaces:** virtual clusters within a cluster; scope names for pods/deployments/
services. Built-ins: `default`, `kube-system`, `kube-public`. **Apply namespaces at the
command line, not in YAML**, so manifests stay reusable.

**Field commands:**

```bash
kubectl get pods -l "app=nginx" -o yaml   # inspect / template
kubectl apply -f deploy.yaml              # declarative
kubectl get deployments,replicasets,pods,services
kubectl scale deployment nginx --replicas=5
kubectl autoscale deployment nginx --min=10 --max=15 --cpu-percent=80
kubectl expose deployment nginx --port 80 --type LoadBalancer  # imperative
kubectl cordon <node>                     # mark unschedulable before maintenance
```

---

## 8. GKE: Kubernetes on Google

**Mental model:** *GKE runs the control plane for you; **nodes are just Compute Engine
VMs** you can see and reason about.*

**What GKE manages:** the entire control plane, plus node auto-repair, auto-upgrade, and
auto-scaling.

**Key concepts:**

- **Nodes = Compute Engine VMs** (`gcloud compute instances list` shows them).
- **Node pools** — a subset of nodes sharing a configuration (CPU/machine type), so
  workloads land on the right hardware.
- **Zonal cluster** — one zone. **Regional cluster** — spread across **three zones**, each
  with a control plane + nodes, for HA. **You can't convert zonal ⇄ regional after
  creation.**
- **Private clusters** hide nodes from the internet; the control plane is reachable by
  **authorized networks** (trusted IP ranges) and internally by Cloud Logging/Monitoring.
- Nodes can pull images from the registry and reach Google services via **Private Google
  Access** without external IPs.

**Field commands:**

```bash
gcloud container clusters create webfrontend --zone $MY_ZONE --num-nodes 2
gcloud container clusters get-credentials webfrontend --zone $MY_ZONE
kubectl create deployment hello-app --image=gcr.io/$PROJECT_ID/hello-app:v1
kubectl scale deployment hello-app --replicas=3
kubectl autoscale deployment hello-app --cpu-percent=80 --min=1 --max=5
kubectl expose deployment hello-app --name=hello-app-service \
  --type=LoadBalancer --port 80 --target-port 8080
kubectl get service            # watch for the EXTERNAL-IP to populate
```

**Anthos (hybrid/multi-cloud), briefly:** run certified Kubernetes on-prem + in-cloud with
a consistent experience; **Istio** service mesh for managing microservices; **Anthos Config
Management** keeps a **git repo as the single source of truth** for cluster config;
**Migrate for Anthos** moves existing VMs/workloads into GKE.

**Gotchas:**

- New clusters/node-pools get **node auto-upgrade on by default** (`--no-enable-autoupgrade`
  to disable).
- A cluster's pod CIDR (`--cluster-ipv4-cidr`) caps node count — plan the range.

---

## 9. Storage & databases

**Mental model:** *First decide the **shape** of your data (blob / relational / key-value /
document / cache), then match it to a service. Don't start from the service.*

### Cloud Storage (object/blob)

- Not a filesystem, not block storage. **Arbitrary bytes addressed by a unique key**, in
  **buckets**. **Objects are immutable** (new version, never in-place edit).
- **Encrypted at rest server-side (free); HTTPS in transit** by default.
- Access via IAM (inherited **project → bucket → object**), **ACLs** (scope + permission),
  or **Signed URLs** (time-boxed, no Google account needed).
- **Object Versioning off ⇒ new overwrites old permanently.** Lifecycle policies transition
  or delete by age/version count.
- **Storage classes:** Standard/Multi-regional/Regional (hot) → **Nearline** (≤ ~monthly) →
  **Coldline** (≤ ~yearly) → **Archive**. Colder = cheaper storage, pricier access +
  minimum-storage-duration.

```bash
gsutil mb gs://$BUCKET                        # make bucket
gsutil cp -v file gs://$BUCKET                # copy (versioned)
gsutil acl ch -u AllUsers:R gs://$BUCKET/x    # make object public
gsutil lifecycle set life.json gs://$BUCKET   # set lifecycle policy
gsutil versioning set on gs://$BUCKET
gsutil rsync -r ./dir gs://$BUCKET/dir        # sync a directory
```

### Databases — the decision table

| Service | Shape | Reach for it when |
|---|---|---|
| **Cloud SQL** | Relational (MySQL/Postgres) | Managed OLTP; scale **vertically** + read replicas; ACID transactions |
| **Cloud Spanner** | Relational, horizontally scalable | Outgrew Cloud SQL; need **global + horizontal scale + strong consistency** (finance, inventory) |
| **Bigtable** | NoSQL wide-column | **Single lookup key**, time-series, huge read/write throughput; HBase API. *Narrow queries.* |
| **Firestore / Datastore** | NoSQL document | App Engine apps; SQL-like queries + multi-row transactions |
| **Memorystore** | In-memory (Redis) | Caching / low-latency lookups |
| **BigQuery** | Columnar analytics warehouse | Ad-hoc SQL over massive data. *Broad-range queries.* |

**Bigtable vs BigQuery:** Bigtable for **narrowly-scoped, low-latency** operational lookups;
BigQuery for **broad analytical** scans. (Bigtable powers Search/Maps/Gmail.)

**Cloud SQL connection choices:**

- Same project + region + VPC → **Private IP** (most secure/performant, never touches
  internet).
- Different region/project → **Cloud SQL Proxy** (handles authn, encryption, key rotation).
- Otherwise → authorize a specific IP over the **external IP** (unencrypted — least
  preferred).

**Gotchas:**

- Cloud SQL: setting storage too low **without auto-increase can lose your SLA**.
- Signed URLs are **out of your control once issued** → always set a short expiry.

---

## 10. Data & analytics

**Mental model:** *Batch vs stream, and managed-cluster vs serverless — those two axes pick
your tool.*

| Service | What it is | Reach for it when |
|---|---|---|
| **Dataproc** | Managed Hadoop/Spark/Hive/Pig | Lift existing Hadoop/Spark jobs; **ephemeral, job-scoped clusters** (spin up ~90 s, bill per second, delete when done; preemptible workers to save $) |
| **Dataflow** | Apache Beam, managed | **One pipeline for batch + stream**; no cluster to size; auto-scales & rebalances; **pairs with Pub/Sub** for real-time |
| **Pub/Sub** | Messaging | **Decouple** producers/consumers; **at-least-once** delivery (dedupe yourself); millions of msgs/sec; push or pull subscribers |
| **BigQuery** | Serverless SQL warehouse | Ad-hoc analytics; **separates storage from compute** (pay separately); long-term storage auto-discounts after 90 days |
| **Datalab** | Managed Jupyter | Interactive Python exploration integrated with BQ/GCE/GCS |

**Canonical Dataflow shape:** read from a **source** (e.g. BigQuery) → **transforms**
(map/reduce steps, elastically scaled, auto-rebalanced to avoid **hotkeys**) → write to a
**sink** (e.g. Cloud Storage).

**ML APIs (pre-built, no training):** Vision, Speech-to-Text, Natural Language, Translation,
Video Intelligence. For custom models: **Vertex AI / ML Engine** + **TensorFlow** (optionally
on **TPUs**).

---

## 11. Load balancing

**Mental model:** *Global LBs sit at Google's edge and route worldwide; regional LBs balance
within one region. Pick by reach and protocol.*

| LB | Scope | Traffic |
|---|---|---|
| **HTTP(S)** | Global | Web; route to nearest healthy backend; enable **Cloud CDN** with a checkbox |
| **SSL proxy** | Global | Non-HTTP TLS; terminates SSL at the edge |
| **TCP proxy** | Global | Non-TLS TCP |
| **Network LB** | Regional | Any port/UDP; non-proxied, uses target pools (hash of src IP/port) |
| **Internal LB** | Regional | Private, internal-IP only (e.g. web tier → business tier) |

- **Managed Instance Groups (MIGs)** + autoscaling are the usual backends; prefer
  **regional** MIGs to survive a zonal failure.
- **Health checks** decide who receives traffic — allow probe ranges **`130.211.0.0/22`**
  and **`35.191.0.0/16`** in your firewall.
- Only **HTTP(S), SSL proxy, TCP proxy** support IPv6 frontends.

---

## 12. Operations: IaC, CI/CD, observability

**Infrastructure as Code:**

- **Deployment Manager** — GCP-native; templates in **YAML + Python + Jinja2**; store &
  version them in Cloud Source Repositories.
- **Terraform** — declarative, provider-based, **incremental execution plans**; configs are
  shareable/reviewable/versioned like code. Use **modules** to reuse resource configs.

**Dev & CI/CD:**

- **Cloud Source Repositories** — private git without running your own server; IAM-protected.
- **Cloud Build** — `gcloud builds submit --config cloudbuild.yaml .`
- **Cloud Functions** — glue event-driven steps (e.g. process an image on GCS upload)
  without provisioning compute.
- **Marketplace** (formerly Cloud Launcher) — deploy vetted software stacks; **you maintain
  the deployed system** (Google patches the base image, not your running instance).

**Observability (Cloud Operations / "Stackdriver"):**

- **Monitoring** (uptime checks, dashboards, alerts) · **Logging** (view/filter/export to
  BigQuery/GCS/Pub-Sub) · **Trace** (latency) · **Error Reporting** · **Debugger** (inspect
  prod state without adding log statements — best with source in Cloud Source Repos).

**API management:**

- **Cloud Endpoints** — easy proxy in front of your API (auth, monitoring, per-caller ID);
  backends on GCP.
- **Apigee Edge** — business-grade API management (rate limiting, quotas, analytics);
  backends need **not** be on GCP; great for peeling a legacy monolith into microservices.

---

## 13. Field recipes

**Make an env var survive a new shell (inside a VM):**
```bash
echo MY_VAR=$MY_VAR >> ~/.profile && source ~/.profile
```

**Attach, format, and mount a data disk:**
```bash
sudo mkfs.ext4 -F -E lazy_itable_init=0,lazy_journal_init=0,discard \
  /dev/disk/by-id/google-DISK
sudo mount -o discard,defaults /dev/disk/by-id/google-DISK /mnt/data
```

**Schedule a backup with cron (every 4 hours):**
```bash
chmod 755 backup.sh
sudo crontab -e        # 0 */4 * * * /path/backup.sh
```

**Deploy a container to GKE and expose it:**
```bash
gcloud container clusters create app --zone $ZONE --num-nodes 2
kubectl create deployment app --image=gcr.io/$PROJECT_ID/app:v1
kubectl expose deployment app --type=LoadBalancer --port 80 --target-port 8080
kubectl get service       # wait for EXTERNAL-IP
```

**Generate CPU load to test autoscaling:**
```bash
dd if=/dev/urandom | gzip -9 >> /dev/null &
```

**Set a Cloud Storage lifecycle (delete objects older than 31 days):**
```json
{ "rule": [ { "action": {"type": "Delete"}, "condition": {"age": 31} } ] }
```
```bash
gsutil lifecycle set life.json gs://$BUCKET
```

---

## 14. Gotcha index

The afternoon-savers, collected:

- **Networks are global; subnets are regional.** Isolation is per-**network**.
- **No traffic flows without a matching firewall rule.** Rules are **stateful**.
- **Machine type, CPU platform, zone, and preemptibility are fixed at VM creation.**
- **You can grow disks but never shrink them.** Same for subnet ranges (one-way expand).
- **Local SSD / RAM disk data is lost on stop/delete.** Only persistent disks survive.
- **Object Versioning off ⇒ writes overwrite permanently.**
- **A child IAM policy can't restrict a parent grant — the more generous policy wins.**
- **Custom roles work at project/org level, not folders.**
- **Cloud NAT ≠ Private Google Access.** NAT → internet; PGA → Google APIs.
- **Deleting/recreating a VM changes its internal IP; the DNS name is stable.**
- **App Engine Standard** sandbox: no local writes, 60 s request timeout, no arbitrary
  binaries. **No undeploy.**
- **Zonal ⇄ regional GKE clusters can't be converted after creation.**
- **GKE node auto-upgrade is on by default.**
- **Preemptible VMs / Dataproc preemptible workers** must be **restartable**.
- **Labels ≠ tags.** Tags drive firewall rules (instances only); labels are org/billing.
- **`EXPOSE` doesn't publish a port** — you still need `docker run -p`.
- **Reserved-but-unused static external IPs cost more than in-use ones.**
- **Pub/Sub is at-least-once** — design consumers to be idempotent.

---

*Companion: [`INSIGHTS.md`](./INSIGHTS.md) — the ranked "what you emphasized most" index
this guide is built on.*
