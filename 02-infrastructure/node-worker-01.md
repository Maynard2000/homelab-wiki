# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its role badge — `diskless-alpine-worker` — designates a minimal-footprint, stateless machine intended to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data-migration concerns.

The node currently runs **no defined services** (`services.defined: []`, `services.detected: []`). It is a bare compute resource, ready to accept workloads as the cluster's needs evolve. Its `future` role of `seaweedfs-volume` indicates a planned expansion into distributed object storage, which would give the cluster a horizontally-scalable S3-compatible layer.

### Current Status

| Field | Value |
|---|---|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | diskless-alpine-worker |

Defined and detected states are fully aligned — **no drift is present**. The node is reachable by discovery, and its runtime role matches the operator-authored intent. The telemetry pipeline (`lab-runner/telemetry_payload.py`) assigns a default role badge of `WORKER` and purpose `"Cluster node."` for any node without explicit metadata, which is consistent with worker-01's bare state.

---

## Configuration & Components

### Hardware

Hardware specs are templated from the inventory source (`~/homelab-iac/inventory.json`), meaning the actual values are resolved at runtime rather than hardcoded in the profile:

| Spec | Source Variable |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

This templating approach keeps `profile_infra.yaml` portable — the same profile can describe different physical machines by swapping inventory values.

### Endpoint

| Field | Source |
|---|---|
| Address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Services

The node has **no services defined, detected, or planned** at this time:

```yaml
services:
  defined: []
  detected: []
  future: []
```

This contrasts sharply with other cluster nodes. For example, `agx-orin` runs three services (qdrant on `6333`, raphael-rag on `8002`, llama-server on `8080`), and `maynard-Z170N-Gaming-5` runs llama-server on `8080`. Worker-01 is intentionally blank — a clean slate awaiting workload assignment.

### Role Roadmap

| Phase | Role |
|---|---|
| Current (defined & detected) | diskless-alpine-worker |
| Future (planned) | seaweedfs-volume |

The `seaweedfs-volume` future role signals that worker-01 is earmarked to become a **SeaweedFS volume server** — a distributed, S3-compatible object store. This would add horizontally-scalable blob storage to the cluster, complementing the AI inference workloads on other nodes. Future roles are excluded from drift calculations per the `state_semantics` in `profile_infra.yaml`.

---

## Deployment & Wiring

### Telemetry Integration

Worker-01 is picked up by the telemetry pipeline automatically. The script `lab-runner/telemetry_payload.py` reads `inventory.json`, iterates all registered nodes, and merges metadata. For nodes without explicit role metadata, it applies defaults:

```python
default(host, {"role_badge": "WORKER", "purpose": "Cluster node.", "expected_services": []})
```

It then walks each node's `services.defined` list, extracting unit names or service names to build the `expected_services` array. Since worker-01 has an empty services list, its `expected_services` will be `[]` — no service health checks are expected.

### Topology & Discovery

The `build_topology_json()` function in the telemetry pipeline reads the inventory JSON and constructs a topology map. Worker-01 appears as a registered node with `registered: true`. Discovery confirms it is reachable and its detected state matches defined state (`drift: none`), meaning the PXE boot and network configuration are functioning correctly.

### Network Boot (PXE)

As a diskless node, worker-01 depends on network boot infrastructure. The boot process typically follows this chain:

1. **[DHCP](/glossary#dhcp)** — node receives an IP address lease.
2. **TFTP/PXE** — bootloader (e.g., iPXE or PXELINUX) is fetched.
3. **Alpine netboot image** — kernel and [initramfs](/glossary#initramfs) are loaded into [RAM](/glossary#ram).
4. **Root filesystem** — either NFS-mounted or overlay-fs in [tmpfs](/glossary#tmpfs).

Because all specs are templated (`${INVENTORY.worker-01.*}`), the exact hardware model, RAM size, and init system are resolved from the inventory at profile-render time.

### Drift Monitoring

The cluster uses a three-state model defined in `profile_infra.yaml`:

- **Defined** — operator-authored intent (authoritative).
- **Detected** — machine-observed reality (read-only, refreshed by discovery).
- **Future** — planned work (excluded from drift calculations).

Worker-01 shows `drift: none`, meaning the discovery process has confirmed that the node's live state matches the operator's intent exactly. No configuration remediation is needed.

### Adding Services (Future)

When worker-01 takes on the `seaweedfs-volume` role, the deployment would follow the cluster's standard pattern:

1. Add service entries under `services.defined` in `profile_infra.yaml` (name, port, unit, state).
2. Create a [systemd](/glossary#systemd) unit file for the service.
3. Enable the unit so it starts on boot.
4. The telemetry pipeline will automatically pick up the new service in its `expected_services` list and begin monitoring it.

No [Ansible](/glossary#ansible) playbooks or systemd units are currently associated with worker-01, consistent with its bare state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. The node downloads its OS image over Ethernet at startup. |
| **TFTP** | Trivial File Transfer Protocol — a simple file-transfer protocol used during PXE boot to deliver small files like bootloaders. |
| **DHCP** | Dynamic Host Configuration Protocol — the network service that automatically assigns IP addresses to devices when they connect. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), as opposed to a short hostname. |
| **S3** | Simple Storage Service — Amazon's object-storage API, now an industry standard. SeaweedFS provides an S3-compatible interface for self-hosted blob storage. |
| **Drift** | The difference between what the operator *intends* a machine to look like (defined) and what it *actually* looks like (detected). Zero drift means perfect alignment. |
| **NFS** | Network File System — a protocol that lets a machine mount a remote directory as if it were

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:31 PM EST.*
