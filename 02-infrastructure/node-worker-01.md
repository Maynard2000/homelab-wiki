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
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the `init` and `docker` fields are especially significant. A diskless Alpine node typically uses a minimal initramfs-based boot process rather than a full systemd installation. Whether Docker is available depends on whether the initramfs image includes container runtime support or whether the node joins the cluster as a Docker Swarm or Kubernetes worker via a bootstrapped overlay.

### Endpoint & Network Identity

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The node is **not registered** (`registered: false`) in the cluster inventory. This means it has not yet been onboarded through the standard registration flow — likely because it is either not yet provisioned, currently offline, or intentionally held in a staging state.

### Services

The services arrays are empty across all three states:

- **Defined:** `[]` — no operator-authored service intent.
- **Detected:** `[]` — no runtime services observed (consistent with unreachable status).
- **Future:** `[]` — no planned services beyond the `seaweedfs-volume` role.

This contrasts sharply with nodes like `agx-orin` (which defines `qdrant`, `raphael-rag`, and `llama-server`) or `maynard-Z170N-Gaming-5` (which runs `llama-server` on port `8080`). `worker-01` is a blank slate.

### Drift Analysis

Drift is **present** because the defined state says `active` but the detected state says `unreachable`. The telemetry pipeline (`lab-runner/telemetry_payload.py`) collects node metadata and merges it with live telemetry. When a node is unreachable, the telemetry collector cannot observe its runtime state, so `detected` fields remain empty or stale. The drift flag is a signal that either:

- The node is powered off or network-disconnected.
- The node's network configuration has changed and discovery can no longer reach it.
- The node has not yet completed its initial PXE boot and registration.

## Deployment & Wiring

### Registration & Onboarding

Since `registered: false`, the node has not completed cluster onboarding. The typical flow for a diskless Alpine worker would be:

1. **PXE boot** — the node's NIC PXE-boots, pulling a minimal Alpine initramfs from the network boot server.
2. **RAM-only root** — the OS loads entirely into RAM. No disk is mounted as root.
3. **Inventory registration** — a first-boot script or Ansible playbook registers the node in `~/homelab-iac/inventory.json`, setting `registered: true` and populating the endpoint fields.
4. **Role assignment** — once registered, the `diskless-alpine-worker` role is applied, and any future role (e.g., `seaweedfs-volume`) can be activated via `profile_infra.yaml` updates.

### Ports & Network

No ports are currently defined or detected. When the `seaweedfs-volume` future role is activated, the node would need to expose SeaweedFS volume server ports (typically `8080` for the volume server and `9333` for the master). These would be added to the `services.defined` block in `profile_infra.yaml` following the same pattern used by other nodes:

```yaml
services:
  defined:
  - name: seaweedfs-volume
    port: '8080'
    unit: seaweedfs-volume.service
    state: enabled
```

### Systemd & Init

The `init` field is templated (`${INVENTORY.worker-01.init}`), so the actual init system is not hardcoded. For a diskless Alpine node, this is typically **OpenRC** or a minimal **busybox init**, not full systemd. If the node transitions to running persistent services like SeaweedFS, an OpenRC service script or a Docker-based deployment would be the expected approach.

### Playbooks & Automation

The node's onboarding and configuration would be managed through the `~/homelab-iac` repository. Ansible playbooks or shell scripts in the IaC repo would handle PXE configuration, inventory registration, and role assignment. The `profile_infra.yaml` file serves as the single source of truth for the node's desired state, and any changes to roles or services should be made there first, then propagated to the node via the automation pipeline.

### Telemetry Integration

The telemetry pipeline reads `inventory.json` and builds a topology JSON (`build_topology_json()`). Each node's metadata is merged via `_merged_meta()`, which extracts `role_badge`, `purpose`, and `expected_services`. For `worker-01`, the default metadata would apply:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]`

The telemetry collector will flag drift when it cannot reach the node, which is exactly what is happening now.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that allows a computer to boot from a network interface instead of a local disk. Essential for diskless nodes. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `worker-01.lab.local`) that uniquely identifies a node on the network. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Drift** | A mismatch between the *defined* (desired) state and the *detected* (actual) state of a node

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:25 PM EST.*
