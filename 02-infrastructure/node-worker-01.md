# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its role badge — `diskless-alpine-worker` — signals a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data migration concerns.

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

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions into the manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the OS image is delivered over the network at boot. Alpine Linux is the chosen base — its ~5 MB minimal ISO footprint and musl-based userspace make it ideal for RAM-only operation. The `init` and `docker` fields are templated, indicating the node's init system and container runtime are configurable per deployment but not yet resolved in the current inventory snapshot.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is **not registered** (`registered: false`) in the cluster inventory, which explains why discovery cannot reach it. Registration is the prerequisite for the telemetry pipeline to begin polling the node.

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. When activated, this node would host SeaweedFS volume servers, contributing distributed object storage capacity to the cluster.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This contrasts with peer nodes like `agx-orin` (which runs `qdrant`, `raphael-rag`, and `llama-server`) or `maynard-Z170N-Gaming-5` (which runs `llama-server`). `worker-01` is intentionally blank — a clean slate awaiting workload assignment.

## Deployment & Wiring

### Registration & Discovery

The node must be registered in `~/homelab-iac/inventory.json` before the telemetry pipeline (`lab-runner/telemetry_payload.py`) can collect data from it. The telemetry collector reads the inventory JSON, iterates over all nodes, and attempts live polling. Unregistered nodes are skipped or reported as unreachable.

To bring `worker-01` online:

1. **Add the node to `inventory.json`** with its IP, SSH port, FQDN, hardware model, RAM, OS, init system, and Docker availability.
2. **Set `registered: true`** in `profile_infra.yaml` (or let the IaC tooling flip this flag).
3. **Verify network boot** — confirm PXE/DHCP delivers the Alpine image and the node reaches the cluster network.
4. **Run discovery** — the telemetry pipeline should transition `status.detected` from `unreachable` to `active`, clearing drift.

### Telemetry Integration

The `telemetry_payload.py` script builds a topology JSON by reading `inventory.json` and merging metadata from a thresholds file. For each node, it extracts the role badge, purpose, and expected services. Since `worker-01` has no defined services, its `expected_services` list will be empty in the topology output. The script's default metadata assigns `role_badge: "WORKER"` and `purpose: "Cluster node."` for nodes without explicit overrides.

### Ports & Firewall

No ports are currently defined for `worker-01`. When the `seaweedfs-volume` role is activated, standard SeaweedFS ports (volume server: 8080, master: 9333, filer: 8888) will need to be opened in the host firewall and declared in the `services.defined` block of `profile_infra.yaml`.

### Systemd & Playbooks

No systemd units or Ansible playbooks are currently associated with `worker-01`. As a diskless node, service management will likely rely on network-delivered configurations or containerized workloads rather than persistent systemd unit files on local disk. Any bringup should follow the **Service Bringup Standard Operating Procedure** documented in `~/homelab-iac/docs/runbooks/service-bringup-sop.md`.

### Drift Resolution

The current drift (`defined: active`, `detected: unreachable`) will resolve once the node is registered and reachable. The `state_semantics` in `profile_infra.yaml` define `defined` as operator-authored intent (authoritative) and `detected` as machine-observed reality (read-only, refreshed by discovery). Until discovery can reach the node, drift will persist by design.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local disk. The node downloads its OS image over the network. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.homelab.local`) that uniquely identifies a host on the network. |
| **S3** | Simple Storage Service — Amazon's object storage API, now an industry standard. SeaweedFS provides an S3-compatible layer. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. Drift signals that the node hasn't converged to its desired configuration. |
| **RAM-only** | A system that runs entirely in volatile memory. All state is lost on reboot, eliminating disk wear and ensuring a clean slate on every boot. |
| **SeaweedFS** | An open-source distributed object storage system designed for handling large amounts of small files with horizontal scalability. |
| **Al

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:30 AM EST.*
