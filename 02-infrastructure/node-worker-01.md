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

Defined and detected states are out of alignment — drift is present. The node is not currently reachable by discovery, and no roles have been observed at runtime. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, which is consistent with worker-01's current bare state.

---

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the inventory source (`~/homelab-iac/inventory.json`):

| Parameter | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, hardware specs are expected to be minimal — Alpine Linux in RAM typically runs comfortably in 1–2 GB. The init system and Docker availability are declared via inventory variables rather than hardcoded, keeping the profile portable across different physical boards.

### Endpoint Configuration

| Field | Value |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |
| Registered | `false` |

The node is **not yet registered** in the inventory. This means discovery and telemetry collection cannot reach it, which directly explains the `unreachable` detected status and the drift flag. Registration is the prerequisite for the node to appear in topology JSON output and for `build_topology_json()` to include live telemetry.

### Roles

| Phase | Roles |
|---|---|
| Defined (intent) | `diskless-alpine-worker` |
| Detected (observed) | *(none)* |
| Future (planned) | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` signals a planned transition from a generic compute worker to a dedicated distributed storage node. Per the `state_semantics` in `profile_infra.yaml`, future roles are **excluded from drift calculations** — they represent planned work, not current gaps.

### Services

No services are defined, detected, or planned in the current profile. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This contrasts with nodes like `agx-orin` (which runs `qdrant`, `raphael-rag`, and `llama-server`) or `maynard-Z170N-Gaming-5` (which runs `llama-server`). Worker-01 is intentionally blank — a clean slate awaiting workload assignment.

---

## Deployment & Wiring

### Registration & Discovery

Worker-01 is currently **unregistered** (`registered: false`). To bring it online:

1. **Inventory registration** — Add the node's IP, SSH port, FQDN, and hardware specs to `~/homelab-iac/inventory.json`. This populates the `${INVENTORY.worker-01.*}` template variables.
2. **Network boot** — Configure PXE/DHCP to serve the Alpine Linux diskless image. The node should boot into RAM and mount any needed filesystems via NFS or tmpfs.
3. **SSH access** — Ensure the SSH port declared in inventory is open and the node accepts key-based authentication from the control plane.

### Telemetry Integration

Once registered, `lab-runner/telemetry_payload.py` will include worker-01 in its topology output. The script's `build_topology_json()` function reads `inventory.json`, iterates over all nodes, and merges metadata via `_merged_meta()`. For worker-01, the default fallback applies:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

This means until explicit metadata is authored, the node will appear as a generic `WORKER` with no expected services — accurate but uninformative. Adding explicit role and service definitions to the inventory will improve telemetry fidelity.

### Drift Resolution

The current drift (`defined: active` vs. `detected: unreachable`) will resolve once:

- The node is physically powered on and network-connected.
- Inventory variables are populated so the profile can resolve endpoints.
- Discovery probes can reach the node's SSH port.

No systemd units or service bringup is required yet — the node has no services to manage. When the `seaweedfs-volume` role is activated, a corresponding service unit (e.g., `seaweedfs-volume.service`) will need to be defined in the profile and deployed following the Service Bringup SOP (`homelab-iac/docs/runbooks/service-bringup-sop.md`).

### Playbook Considerations

As a diskless node, worker-01 does not require disk imaging or persistent configuration management. Ansible playbooks targeting this node should focus on:

- **Boot-time configuration** — kernel parameters, initrd setup, network boot scripts.
- **Ephemeral workload deployment** — pushing containers or binaries to RAM-backed storage at runtime.
- **Health checks** — lightweight probes to confirm the node is alive and responsive, since there is no persistent state to verify.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a computer to boot an OS from a network server instead of a local disk. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed storage systems. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote command-line access to machines. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific machine (e.g., `worker-01.lab.local`). |
| **Drift** | A mismatch between *defined* state (what the operator intends) and *detected* state (what the machine actually shows). Drift signals misconfiguration or unreachable nodes. |
| **Diskless** | A system with no local storage for the OS; it boots and runs entirely from RAM, typically via network boot. |
| **SeaweedFS** | An open-source distributed object storage system designed for horizontal scalability and small-file performance. |
| **Telemetry** | Automated collection of metrics and status data from nodes, used for monitoring and topology mapping. |
| **Inventory** | The authoritative JSON file (`inventory.json`) listing all cluster nodes, their hardware specs, and connection details. |
| **RAM**

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:17 AM EST.*
