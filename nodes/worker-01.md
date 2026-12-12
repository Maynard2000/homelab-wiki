# Node Deep-Dive: `worker-01`

## Overview

`worker-01` is a Raspberry Pi 4 Model B (Rev 1.1) running a diskless Alpine Linux configuration in the homelab. It carries the role **diskless-alpine-worker** and is designed to run stateless workloads via an immutable overlayroot filesystem. The node was renamed from `pi4-worker-01` to `worker-01` across telemetry metadata, triage, and inventory.

## Hardware Profile

| Spec | Detail |
|---|---|
| Model | Raspberry Pi 4 Model B Rev 1.1 |
| CPU | 4 cores, max 1.5 GHz (cur 1.1 GHz) |
| Network | eth0 @ 1000 Mb/s |
| MAC | `dc:a6:32:4e:56:be` |
| NIC Driver | bcmgenet |
| OS | Alpine Linux (diskless) |
| Init | OpenRC |

No GPU, PCI devices, or block devices are detected—consistent with a diskless configuration where the root filesystem lives in RAM via overlayroot.

## Endpoint & Addressing

| Node | IP | SSH Port |
|---|---|---|
| `worker-01` | `192.168.1.196` | via inventory |

All addressing resolves through the `homelab-iac` inventory (`~/homelab-iac/inventory.ini`). No hardcoded IPs or port literals are used in service configs—everything resolves through inventory variables.

## Role & Architecture

**Defined role:** `diskless-alpine-worker`

This node is intentionally stateless. The overlayroot mechanism mounts the root filesystem as a RAM-based overlay, meaning any writes are ephemeral and vanish on reboot. This makes the node ideal for:

- Disposable task execution
- Sandbox workloads that need guaranteed clean state
- Workloads where persistence is handled externally

**Future role:** `seaweedfs-volume` — planned but not yet deployed.

## Services

Currently, **no services are defined or detected** on `worker-01`. The node's service lists in both `profile_infra.yaml` and `worker-01.yaml` show empty arrays for `defined`, `detected`, and `future`. The node is in a clean, idle state with no running workloads.

## Telemetry & Monitoring

The `lab-runner/telemetry_payload.py` script collects telemetry across all nodes. For `worker-01`, the telemetry metadata defaults to:

- **Role badge:** `WORKER`
- **Purpose:** "Cluster node."
- **Expected services:** `[]` (empty)

The telemetry system merges `expected_services` from both the inventory metadata and any `services.defined` entries in `profile_infra.yaml`. Since `worker-01` has no defined services, its expected services list remains empty.

## Deployment & Wiring

### How It's Managed

`worker-01` is registered in the `homelab-iac` inventory and managed through:

- **`profile_infra.yaml`**: Declares the node's role, hardware specs, and service intent
- **`worker-01.yaml`**: Stores probed hardware facts (CPU, NIC, memory) from discovery
- **`inventory.ini`**: Provides IP, SSH port, and FQDN resolution

### Service Bringup SOP (If Needed)

Per the `service-bringup-sop.md` runbook, if services are added to `worker-01` in the future:

1. **Select node:** `worker-01` is already registered
2. **Prepare directory:** Create `/opt/<service>` on the node
3. **Deploy service:** Use Ansible playbooks (`~/homelab-iac/playbooks/<service>.yml`)
4. **Start service:** Enable via OpenRC (Alpine's init system)
5. **Verify:** Check status and logs

### Data Flow

- **Inbound:** SSH from control nodes (via inventory-resolved IP/port)
- **Outbound:** None currently (no services running)
- **Telemetry:** Probed facts (`worker-01.yaml`) are refreshed by discovery scripts

## State Semantics

Per `profile_infra.yaml`:

- **`defined`**: Operator-authored intent; authoritative
- **`detected`**: Machine-observed reality; read-only, refreshed by discovery
- **`future`**: Planned work; excluded from drift calculations

`worker-01` shows **drift: none**—defined and detected states are aligned.

## Recent Git Changes

Recent commits touching `worker-01` or related infrastructure:

- `f29edaa`: Sync TOOL SAFETY INVARIANT with harness policy
- `dac8ccd`: 2-stage stall abort, ticket dedup, secret redaction
- `3b90bcc`: Extract 4-phase state machine (PLAN→VALIDATE→EXECUTE→UPDATE_STATE)
- `dfe0085`: Send deleted document paths during incremental sync_rag
- `aafa184`: Include OtterWiki in sync_rag and sync Qdrant on every commit

These changes affect the broader homelab orchestration but do not alter `worker-01`'s current stateless configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA/Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | `homelab-iac` repo declares all node configs; no manual SSH changes |
| **RAM** | Random Access Memory | `worker-01` runs entirely in RAM via overlayroot |
| **NIC** | Network Interface Card | eth0 @ 1000 Mb/s is the only network path |
| **SSH** | Secure Shell | Remote access protocol; port resolved via inventory |
| **FQDN** | Fully Qualified Domain Name | Inventory variable for DNS resolution |
| **SOP** | Standard Operating Procedure | Service bringup runbook ensures repeatable deployments |
| **RAG** | Retrieval-Augmented Generation | Recent commits sync RAG data; `worker-01` could host RAG services |
| **Qdrant** | (vector DB name) | Vector database for RAG; currently on `agx-orin`, not `worker-01` |
| **MAC** | Media Access Control | Hardware address `dc:a6:32:4e:56:be` identifies the Pi on the network |
| **OpenRC** | (init system name) | Alpine Linux uses OpenRC instead of systemd for service management |
| **overlayroot** | (kernel feature) | Mounts root as RAM overlay; all writes vanish on reboot |
| **drift** | (state concept) | Difference between `defined` (intent) and `detected` (reality); `worker-01` has none |
| **Ansible** | (automation tool) | Playbooks in `homelab-iac` deploy services to nodes like `worker-01` |
| **YAML** | YAML Ain't Markup Language | Config format for `profile_infra.yaml` and `worker-01.yaml` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:52 AM EST.*
