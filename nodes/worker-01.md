# Node Deep-Dive: worker-01

## Overview

`worker-01` is a Raspberry Pi 4 Model B (Rev 1.1) serving as a diskless Alpine Linux compute node in the homelab. It was recently renamed from `pi4-worker-01` to `worker-01` across telemetry metadata, triage, and inventory (commit `da25942`). The node carries the role **diskless-alpine-worker** and is designed to run stateless workloads via an immutable overlayroot filesystem, with a verified `reset_sandbox` tool for clean-slate recovery.

## Hardware Profile

| Spec | Detail |
|---|---|
| Model | Raspberry Pi 4 Model B Rev 1.1 |
| CPU | 4 cores, max 1.5 GHz |
| Network | eth0 @ 1000 Mb/s |
| MAC | `dc:a6:32:4e:56:be` |
| NIC Driver | bcmgenet |
| OS | Alpine Linux (diskless) |
| Init | OpenRC |

No GPU, PCI devices, or block devices are detected—consistent with a diskless configuration where the root filesystem lives in RAM via overlayroot.

## Endpoint & Addressing

| Node | IP | SSH Port |
|---|---|---|
| `worker-01` | `192.168.1.196` | `${INVENTORY.worker-01.ssh_port}` |

All addressing resolves through the `homelab-iac` inventory (`~/homelab-iac/inventory.ini`). No hardcoded IPs or port literals are used in service configs—everything resolves through inventory variables.

## Role & Architecture

**Defined role:** `diskless-alpine-worker`

This node is intentionally stateless. The overlayroot mechanism mounts the root filesystem as a RAM-based overlay, meaning any writes are ephemeral and vanish on reboot. This makes the node ideal for:

- Disposable task execution
- Sandbox workloads that need guaranteed clean state
- Workloads where persistence is handled externally

**Future role:** `seaweedfs-volume` — planned but not yet deployed.

## Services

Currently, **no services are defined or detected** on `worker-01`. The node's service list is empty:

- **Defined:** none
- **Detected:** none
- **Future:** none

This is by design. As a diskless worker, it doesn't run persistent daemons. Workloads are pushed to it on-demand via Ansible playbooks from `~/homelab-iac/playbooks/`.

## Key Tooling: reset_sandbox

Recent commits introduced a critical capability for this node:

1. **`reset_sandbox` tool** (commit `e6c5a74`) — A verified tool for immutable overlayroot reset. It passes the `homelab-iac` inventory.ini and verifies boot timestamp changes to confirm the reset actually occurred.
2. **Confirmation gate** (commit `e79e263`) — `reset_sandbox` was added to the mutating_tools confirmation gate, meaning it requires explicit operator approval before execution.
3. **Hang-watchdog** (commit `5bd72a6`) — A 180-second background hang-watchdog is wired into task heartbeats and the ticket engine, ensuring that if a task on this node hangs, it gets detected and handled.

## Deployment & Wiring

Per the service bringup SOP:

- **Inventory source:** `~/homelab-iac/inventory.ini`
- **IaC repo:** `~/homelab-iac`
- **Deployment method:** Ansible playbooks (e.g., `~/homelab-iac/playbooks/<service>.yml`)
- **Init system:** OpenRC (Alpine Linux)
- **Verification:** Health checks, log review, and rollback procedures apply

The node is registered in `profile_infra.yaml` with status **active** and **zero drift** between defined and detected state.

## Data Flow Summary

```
Operator → homelab-iac (Ansible) → worker-01 (192.168.1.196)
                                         ↓
                                  overlayroot (RAM)
                                         ↓
                                  Task execution (ephemeral)
                                         ↓
                                  reset_sandbox → clean slate
```

The node receives work via Ansible, executes in ephemeral RAM, and can be reset to a known-good state via `reset_sandbox` with verified boot timestamp confirmation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:21 AM EST.*
