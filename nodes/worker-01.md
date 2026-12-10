# Node Deep-Dive: `worker-01`

## Overview

`worker-01` is a Raspberry Pi 4 Model B (Rev 1.1) running a diskless Alpine Linux configuration in the homelab. It was renamed from `pi4-worker-01` to `worker-01` across telemetry metadata, triage, and inventory (commit `da25942`). The node carries the role **diskless-alpine-worker** and is designed to run stateless workloads via an immutable overlayroot filesystem, with a verified `reset_sandbox` tool for clean-slate recovery.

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

Currently, **no services are defined or detected** on `worker-01`. The node's service lists are all empty in `profile_infra.yaml`:

- **Defined:** `[]`
- **Detected:** `[]`
- **Future:** `[]`

This is by design. As a diskless worker, `worker-01` does not host persistent daemons. It serves as an ephemeral compute target—tasks are dispatched, executed, and the state is wiped on reboot or via `reset_sandbox`.

## Tooling & Recent Changes

Several recent commits hardened the tooling around `worker-01`:

- **`reset_sandbox` tool** (commits `e6c5a74`, `3aa41d3`, `e79e263`): A verified tool for immutable overlayroot reset. It passes the `homelab-iac` inventory.ini and verifies boot timestamp changes to confirm the reset succeeded. It was added to the mutating_tools confirmation gate, meaning it requires explicit operator approval before execution.
- **Hang-watchdog** (commit `5bd72a6`): A 180-second background hang-watchdog is wired into task heartbeats and the ticket engine, ensuring that if a dispatched task on `worker-01` stalls, it is detected and handled.
- **Tool hardening** (commit `4cea7fc`): Fence/think stripping and syntax retry logic was hardened for tool creation, improving reliability of automated tooling.

## Deployment & Wiring

`worker-01` is managed through the standard homelab IaC pipeline:

1. **Inventory:** The node is registered in `~/homelab-iac/inventory.ini` with its IP (`192.168.1.196`), SSH port, and FQDN resolved via inventory variables.
2. **Profile:** `profile_infra.yaml` tracks the node's hardware specs, roles, and service state. The node's status is `active` with zero drift between defined and detected state.
3. **Service bringup (if needed):** Per the service bringup SOP, any future service would follow the standard flow—select the node, create a directory at `/opt/<service>`, deploy via Ansible playbooks (`~/homelab-iac/playbooks/<service>.yml`), start via OpenRC, and verify.
4. **Reset:** The `reset_sandbox` tool provides a verified, gated mechanism to wipe the overlay and reboot to a clean state, using the inventory to confirm the target node.

## Data Flow Summary

```
Operator / Raphael
  → homelab-iac inventory.ini (resolve worker-01 endpoint)
    → SSH to 192.168.1.196
      → Execute task on ephemeral overlayroot
      → 180s hang-watchdog monitors heartbeat
      → reset_sandbox (gated) wipes state on demand
```

The node is a pure compute endpoint—no inbound service ports, no persistent data, no systemd/OpenRC units running by default. All state is transient, and all management flows through the central IaC repository and inventory system.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:56 PM EST.*
