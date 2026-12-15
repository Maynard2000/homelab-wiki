# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its defined role badge — `diskless-alpine-worker` — signals a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments — the YAML declares *what* to expect, while `inventory.json` supplies *where* and *how much*.

| Spec | Source Template |
|---|---|
| Model / hardware | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

Because the node is diskless, the `init` field is critical — it defines how the node's init system (likely OpenRC on Alpine) bootstraps services from a RAM-based root filesystem. The `docker` field indicates whether container runtime support is expected, which would be essential for the planned `seaweedfs-volume` role.

### Endpoint & Network Identity

The node's network identity is fully templated:

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

The `registered: false` flag means the node has **not yet been onboarded** into the cluster's registration system. It exists in the IaC profile as a planned resource but is not yet discoverable or managed by automation. This is consistent with the `detected: unreachable` status — discovery tools cannot reach a node that hasn't completed registration.

### Role Definitions

| Category | Roles |
|---|---|
| Defined (intent) | diskless-alpine-worker |
| Detected (observed) | *(none)* |
| Future (planned) | seaweedfs-volume |

The `future` role `seaweedfs-volume` is explicitly excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. This means the gap between `diskless-alpine-worker` (defined) and no detected roles does **not** factor in the planned seaweedfs role — drift is measured only against what's currently intended.

### Services

The services arrays are all empty:

- **Defined:** `[]` — no services are declared as expected.
- **Detected:** `[]` — no services observed at runtime.
- **Future:** `[]` — no services planned yet (the seaweedfs-volume role may add entries here later).

This contrasts sharply with nodes like `agx-orin` (which defines qdrant on port 6333, raphael-rag on 8002, and llama-server on 8080) or `maynard-Z170N-Gaming-5` (llama-server on 8080). `worker-01` is intentionally blank — a clean slate.

---

## Deployment & Wiring

### Registration & Discovery

Since `registered: false`, `worker-01` is not yet wired into the cluster's discovery or telemetry pipeline. The telemetry system (`lab-runner/telemetry_payload.py`) builds topology from `inventory.json` and collects live telemetry only for reachable, registered nodes. Until registration completes, `worker-01` will not appear in topology JSON output or drift reports beyond its static profile entry.

To bring the node online:

1. **Complete PXE/network boot setup** so the Alpine node can reach the network and obtain an IP.
2. **Set `registered: true`** in `profile_infra.yaml` (or via the inventory pipeline).
3. **Verify SSH reachability** on the templated `ssh_port` so discovery can probe the node.
4. **Confirm role detection** — once reachable, discovery should observe the `diskless-alpine-worker` role and clear drift.

### Drift Resolution

Drift is currently `present` because the defined status is `active` but detected status is `unreachable`. Once the node boots and becomes reachable, the detection cycle should update `detected` to `active`, resolving drift. If the node remains unreachable after registration, investigate network connectivity, PXE configuration, and DHCP/DNS resolution for the templated FQDN.

### Future: SeaweedFS Volume Integration

When the `seaweedfs-volume` role is activated, expect new entries in:

- `roles.defined` — add `seaweedfs-volume`
- `services.defined` — add seaweedfs volume server unit, port, and state
- `services.future` — may stage the service before enabling it

The node's diskless nature makes it well-suited for SeaweedFS volume servers that use RAM-backed or ephemeral storage tiers, though persistent volume configuration will need careful design to avoid data loss on reboot.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol that lets a computer boot from the network instead of a local disk. Essential for diskless nodes like `worker-01`. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable config files (like YAML) instead of manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `worker-01.lab.local`), including both hostname and domain. |
| **Drift** | The difference between what's *defined* (intended state) and what's *detected* (actual observed state). Drift means the node isn't matching its expected configuration. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard. SeaweedFS provides an S3-compatible layer. |
| **OpenRC** | A dependency-based init system used by Alpine Linux, as an alternative to systemd. Manages services on boot. |
| **RAM-backed** | Storage that lives in volatile memory — fast but lost on power-off or reboot. Common in diskless setups. |
| **Telemetry** | Automated collection of runtime data (status, services, metrics) from nodes, used for monitoring and drift detection. |
| **SeaweedFS** | An open-source distributed file system optimized for small files, providing S3-compatible object storage with horizontal scalability.

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:07 PM EST.*
