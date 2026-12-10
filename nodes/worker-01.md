# Node Deep-Dive: worker-01

## Overview

`worker-01` is a Raspberry Pi 4 Model B (Rev 1.1) serving as a diskless Alpine Linux compute node in the homelab. It was renamed from `pi4-worker-01` to `worker-01` across telemetry metadata, triage, and inventory (commit `da25942`). The node carries the role **diskless-alpine-worker** and is designed to run stateless workloads via an immutable overlayroot filesystem, with a verified `reset_sandbox` tool for clean-slate recovery.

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

| Node | SSH Port |
|---|---|
| `worker-01` (`192.168.1.196`) | via inventory |

All addressing resolves through the `homelab-iac` inventory (`~/homelab-iac/inventory.ini`). No hardcoded IPs or port literals are used in service configs—everything resolves through inventory variables.

## Role & Architecture

**Defined role:** `diskless-alpine-worker`

This node is intentionally stateless. The overlayroot mechanism mounts the root filesystem as a RAM-based overlay, meaning any writes are ephemeral and vanish on reboot. This makes the node ideal for:

- Disposable task execution
- Sandbox workloads that need guaranteed clean state
- Workloads where persistence is handled externally

**Future role:** `seaweedfs-volume` — planned but not yet deployed.

## Services

Currently, **no services are defined or detected** on `worker-01`. The node's service lists are all empty:

```yaml
services:
  defined: []
  detected: []
  future: []
```

This is by design. As a diskless worker, `worker-01` does not host persistent daemons. It receives tasks, executes them in its ephemeral environment, and returns results. Any service deployment would follow the standard bring-up SOP:

1. Select the node (`worker-01`)
2. Create a service directory (`/opt/<service>`)
3. Deploy via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`)
4. Start and enable using OpenRC
5. Verify health and logs

## Key Tooling & Recent Changes

Recent commits have hardened the node's operational tooling:

- **`reset_sandbox`** (commits `e6c5a74`, `3aa41d3`, `e79e263`): A verified tool for immutable overlayroot reset. It passes the `homelab-iac` inventory, verifies boot timestamp changes to confirm a clean reboot, and is gated behind a mutating-tools confirmation fence. This is the primary mechanism for returning `worker-01` to a known-good state.
- **Hang-watchdog** (commit `5bd72a6`): A 180-second background watchdog wired into task heartbeats and the ticket engine. If a task on `worker-01` stops reporting, the watchdog triggers recovery.
- **Tool hardening** (commit `4cea7fc`): Fence/think stripping and syntax retry logic for `create_tool`, improving reliability of tool generation on the node.

## Drift & Status

| Status Field | Value |
|---|---|
| Defined | active |
| Detected | active |
| Drift | none |

No configuration drift exists. The node's defined state matches its detected state perfectly.

## Data Flow Summary

```
Task dispatch → worker-01 (RAM overlay)
       ↓
  Execute in ephemeral env
       ↓
  Heartbeat → watchdog (180s timeout)
       ↓
  Result returned / reset_sandbox on completion
```

The node never persists state locally. All durable data flows through external systems (the control node, inventory, or future seaweedfs volume). The `reset_sandbox` tool guarantees that even if a task leaves artifacts, a single reboot restores the pristine Alpine base image.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:50 AM EST.*
