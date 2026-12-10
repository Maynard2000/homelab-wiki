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
| `worker-01` (`192.168.1.196`) | `${INVENTORY.worker-01.ssh_port}` | via inventory |

All addressing resolves through the `homelab-iac` inventory (`~/homelab-iac/inventory.ini`). No hardcoded IPs or port literals are used in service configs—everything resolves through inventory variables.

## Role & Architecture

**Defined role:** `diskless-alpine-worker`

This node is intentionally stateless. The overlayroot mechanism mounts the root filesystem as a RAM-based overlay, meaning any writes are ephemeral and vanish on reboot. This makes the node ideal for:

- Disposable task execution
- Sandbox workloads that need guaranteed clean state
- Workloads where persistence is handled externally

**Future role:** `seaweedfs-volume` — planned but not yet deployed.

## Services

Currently, **no services are defined or detected** on `worker-01`. The node operates as a bare compute target. When services are eventually deployed here, the standard bring-up SOP applies:

1. **Select node** — confirm `worker-01` in the `homelab-iac` inventory.
2. **Prepare directory** — create `/opt/<service>` on the node.
3. **Deploy via Ansible** — run the relevant playbook from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start & enable** — use OpenRC (Alpine's init system) to start and enable the service.
5. **Verify** — health check, review logs, rollback if needed.

## Key Tooling: reset_sandbox

Recent commits added a verified `reset_sandbox` tool specifically for this node's immutable architecture:

- **Commit `e6c5a74`:** Added `reset_sandbox` for immutable overlayroot reset — wipes all ephemeral writes and restores the node to a known-good baseline.
- **Commit `3aa41d3`:** Wired `reset_sandbox` to pass `homelab-iac` inventory.ini and verify boot timestamp changes, confirming a true reboot occurred.
- **Commit `e79e263`:** Added `reset_sandbox` to the mutating_tools confirmation gate, requiring explicit operator approval before execution.

This tool is critical for the node's operational model: any corrupted state, failed task, or security concern can be resolved with a single verified reset rather than manual intervention.

## Data Flow & Wiring

```
Operator / Automation
        │
        ▼
  homelab-iac inventory.ini
  (resolves worker-01 IP, SSH port, FQDN)
        │
        ▼
  SSH → worker-01 (192.168.1.196)
        │
        ▼
  OpenRC init (Alpine Linux)
  overlayroot = RAM-backed rootfs
        │
        ▼
  Stateless workload execution
  (no persistent services currently)
```

The node has no systemd units, no running daemons, and no loaded models. Its `status.drift` is `none`, meaning defined intent matches detected reality perfectly.

## Recent Commit History

| Commit | Summary |
|---|---|
| `e79e263` | reset_sandbox added to confirmation gate |
| `3aa41d3` | reset_sandbox wired to inventory + boot verify |
| `e6c5a74` | reset_sandbox tool created |
| `da25942` | Renamed pi4-worker-01 → worker-01 |
| `5bd72a6` | 180s hang-watchdog wired into task heartbeats |

## Summary

`worker-01` is a minimal, stateless Raspberry Pi 4 compute node. It runs no services today but is fully registered in the homelab inventory, carries a verified sandbox-reset tool for clean recovery, and follows the standard Ansible-driven deployment SOP when future workloads (such as the planned `seaweedfs-volume` role) are assigned to it.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:11 AM EST.*
