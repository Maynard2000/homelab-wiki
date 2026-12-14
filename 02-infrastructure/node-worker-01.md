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

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments and avoids hardcoding IPs or hardware details into the declarative manifest.

| Spec | Source Template |
|---|---|
| Model | `${INVENTORY.worker-01.hardware}` |
| RAM | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init system | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Endpoint

| Field | Template |
|---|---|
| IP address | `${INVENTORY.worker-01.ip}` |
| SSH port | `${INVENTORY.worker-01.ssh_port}` |
| FQDN | `${INVENTORY.worker-01.fqdn}` |

### Roles

| State | Roles |
|---|---|
| Defined | `diskless-alpine-worker` |
| Detected | *(none)* |
| Future | `seaweedfs-volume` |

The `future` role `seaweedfs-volume` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`. It represents planned work, not a current obligation.

### Services

No services are defined, detected, or planned in the current manifest. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. This contrasts with peer nodes like `agx-orin` (which runs `qdrant`, `raphael-rag`, and `llama-server`) or `maynard-Z170N-Gaming-5` (which runs `llama-server` on port 8080).

### Registration

The node is **not registered** (`registered: false`). This means it is declared in the profile but has not yet completed the registration handshake with the cluster's discovery or telemetry layer. Until registration completes, the node will not appear in live telemetry collected by `lab-runner/telemetry_payload.py`.

## Deployment & Wiring

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script builds a topology JSON from `inventory.json` and merges metadata from a defaults file. For `worker-01`, the default metadata assigns:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** *(empty list)*

The script iterates over `services.defined` entries, extracting `unit` or `name` fields to populate `expected_services`. Since `worker-01` has no defined services, this list remains empty.

### Drift Detection

Drift is computed by comparing `status.defined` against `status.detected`. For `worker-01`:

- **Defined:** `active` — the operator intends this node to be running.
- **Detected:** `unreachable` — discovery cannot reach the node.
- **Drift:** `present` — the mismatch triggers a drift flag.

This drift signal would surface in any dashboard or alerting pipeline that reads the `status.drift` field from `profile_infra.yaml`.

### Bringing the Node Online

To resolve drift and bring `worker-01` into alignment:

1. **Verify network boot** — confirm PXE/DHCP is serving the Alpine diskless image to the node's MAC address.
2. **Check inventory values** — ensure `~/homelab-iac/inventory.json` contains valid `ip`, `ssh_port`, and `fqdn` entries for `worker-01`.
3. **Set `registered: true`** — once the node is reachable and telemetry is flowing, update the profile to mark it registered.
4. **Re-run discovery** — confirm `status.detected` transitions from `unreachable` to `active`, clearing the drift flag.

### Future: SeaweedFS Volume

When the `seaweedfs-volume` role is activated, expect new entries in `services.defined` with a SeaweedFS volume server unit and port. This would transform `worker-01` from a bare compute node into a distributed storage participant, complementing the cluster's existing services.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **PXE** | Preboot Execution Environment — a protocol allowing a machine to boot from the network without a local disk. |
| **S3** | Simple Storage Service — Amazon's object storage API, widely adopted as a standard for distributed storage systems. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to an IP address (e.g., `worker-01.homelab.local`). |
| **Drift** | A mismatch between operator-defined intent (`defined`) and machine-observed reality (`detected`). |
| **RAM disk** | A portion of RAM treated as a block device, used here as the root filesystem for a diskless node. |
| **SeaweedFS** | An open-source distributed object store providing S3-compatible APIs with horizontal scalability. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled manifests rather than manual configuration. |
| **Telemetry** | Automated collection of runtime data (status, services, models) from cluster nodes for monitoring and drift detection. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox, commonly used in containerized and diskless deployments. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:29 AM EST.*
