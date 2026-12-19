# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its defined role badge — `diskless-alpine-worker` — designates a minimal-footprint, stateless machine intended to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data-migration concerns.

The node currently runs **no defined services** (`services.defined: []`, `services.detected: []`). It is a bare compute resource, ready to accept workloads as the cluster's needs evolve. Its `future` role of `seaweedfs-volume` indicates a planned expansion into distributed object storage, which would give the cluster a horizontally-scalable S3-compatible layer.

### Current Status

| Field | Value |
|---|---|
| Status (defined) | active |
| Status (detected) | unreachable |
| Drift | present |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | *(none)* |

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime.

---

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hard-coding IPs, RAM sizes, or OS versions into the declarative profile.

| Spec | Source |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

The `init` and `docker` fields are tracked per-node, consistent with the pattern used across the cluster (e.g., `agx-orin`, `maynard-Z170N-Gaming-5`). This allows the IaC pipeline to generate correct systemd unit files or Docker Compose overlays depending on the node's runtime environment.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is **not registered** (`registered: false`), meaning it has not yet been onboarded into the active discovery or telemetry pipeline. Registration is the prerequisite for the node to appear in topology maps, health dashboards, and automated drift detection.

### Roles

| Category | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition. SeaweedFS is a distributed object store with an S3-compatible API. When activated, this node would hold volume servers contributing storage capacity to the cluster's object layer. Per the `state_semantics` in `profile_infra.yaml`, future roles are **excluded from drift calculations** — they represent planned work, not current intent.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This contrasts with nodes like `agx-orin` (running `qdrant`, `raphael-rag`, `llama-server`) or `maynard-Z170N-Gaming-5` (running `llama-server` on port `8080`).

---

## Deployment & Wiring

### Telemetry & Discovery

The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and service state. For `worker-01`, the default payload assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty)

The telemetry collector merges defined services from `profile_infra.yaml` into the expected-services list. Since `worker-01` has no defined services, the expected list remains empty. The topology JSON builder (`build_topology_json`) reads `inventory.json` and produces a node map — but because `worker-01` is unregistered and unreachable, it will appear in the topology with a degraded or missing status.

### Drift Detection

Drift is computed by comparing `defined` (operator-authored intent) against `detected` (machine-observed reality). For `worker-01`:

- **Defined status:** `active` — the operator intends this node to be running.
- **Detected status:** `unreachable` — discovery cannot reach the node.
- **Drift:** `present` — the mismatch triggers a drift flag.

This drift signal should prompt investigation: is the node powered off? Is the network path broken? Has the PXE boot configuration changed? The node's diskless nature means a network or DHCP failure renders it completely inoperable — there is no local fallback.

### Bringing the Node Online

To resolve drift and activate `worker-01`:

1. **Verify network boot infrastructure** — confirm the PXE/DHCP/TFTP services are operational and serving the correct Alpine Linux image.
2. **Register the node** — set `registered: true` in the inventory so discovery and telemetry can track it.
3. **Confirm reachability** — ensure the IP address in `inventory.json` is assigned and SSH is accessible on the configured port.
4. **Validate role detection** — once reachable, discovery should observe the `diskless-alpine-worker` role and clear the detected-role gap.

### Future: SeaweedFS Volume Server

When the `seaweedfs-volume` role is activated, the node will require:

- A SeaweedFS volume server binary or container.
- Network connectivity to the SeaweedFS master servers.
- Defined service entries in `profile_infra.yaml` with appropriate port mappings and systemd units (or Docker service definitions).
- Sufficient RAM to buffer volume operations (diskless nodes rely entirely on memory).

This expansion would transform `worker-01` from a passive compute resource into an active participant in the cluster's storage layer.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network automatically. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol often used alongside PXE to deliver boot images. |
| **S3** | Simple Storage Service — Amazon's object-storage API, widely adopted as a de facto standard for compatible storage systems. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable configuration files rather than manual processes. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `worker-01.lab.local`). |
| **Drift** | A mismatch between the operator-defined desired state and the machine-observed actual state. |
| **SeaweedFS** | An open-source distributed object store providing S3-compatible storage with horizontal scalability. |
| **RAM** | Random Access Memory — volatile memory; diskless nodes run entirely from RAM, losing all state on reboot. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:34 PM EST.*
