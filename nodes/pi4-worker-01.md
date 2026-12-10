# Node Deep-Dive: `worker-01` (`192.168.1.196`)

## Overview

`worker-01` is a Raspberry Pi 4 Model B (Rev 1.1) operating as a **diskless worker node** in the homelab cluster. It was renamed from `pi4-worker-01` to `worker-01` across telemetry metadata, triage, and inventory (commit `da25942`). The node is reachable at **192.168.1.196** and runs a transient, RAM-only Alpine Linux environment with no persistent OS on local storage.

---

## What Is Installed / Configured

`worker-01` runs a **diskless Alpine Linux RAM netboot** environment. There is no persistent OS on local storage. The node boots entirely from the network, loads its root filesystem into RAM, and operates as a transient compute resource.

| Layer | Status |
|---|---|
| **Hardware** | Raspberry Pi 4 Model B Rev 1.1 |
| **Network** | `eth0` up at 1000 Mb/s |
| **Storage** | No block devices — RAM only |
| **OS** | Alpine Linux (aarch64), diskless |
| **Init** | OpenRC (Alpine default) |

---

## Hardware Inventory

| Component | Detail |
|---|---|
| **Node** | `worker-01` (`192.168.1.196`) |
| **Model** | Raspberry Pi 4 Model B Rev 1.1 |
| **CPU Cores** | 4 (ARM Cortex-A72, aarch64) |
| **CPU Clock** | Max 1500 MHz, running at **1100 MHz** |

- **GPU:** None detected (`gpu_lines: []`)
- **Memory:** Not reported — capacity and slot fields are empty in probe data
- **Block Devices:** None enumerated — confirms diskless operation
- **PCI Devices:** None (expected — Pi 4 has no PCI bus)
- **Network:** `eth0` — up, 1000 Mb/s, MAC `dc:a6:32:4e:56:be`, driver `bcmgenet`

### Notable Observations

- **CPU is throttled.** The current clock (1100 MHz) is well below the 1500 MHz maximum. This is typical for a Pi 4 under thermal or power constraints and limits sustained compute throughput.
- **No persistent storage.** All writes are ephemeral. Any state must be pushed back to the control plane or re-fetched on reboot.
- **No Docker.** The node does not run containerized workloads; it serves as a lightweight, bare-metal compute target.

---

## Role in the Cluster

`worker-01` is registered in the homelab inventory and referenced in the **Service Bringup SOP** (`homelab-iac/docs/runbooks/service-bringup-sop.md`) as a valid target node for service deployment alongside `orin` and `appliance`. Its role is that of a **transient compute worker** — it can receive and execute tasks but does not host persistent services.

Unlike heavier nodes in the cluster (e.g., `agx-orin` running Qdrant, Raphael-RAG, and llama-server; or `maynard-Z170N-Gaming-5` running inference with a GTX 1080 Ti), `worker-01` carries **no defined services** in `profile_infra.yaml`. It is a pure execution target.

---

## Deployment & Wiring

### How Services Reach `worker-01`

Per the Service Bringup SOP, deploying to `worker-01` follows this flow:

1. **Select node** — `worker-01` is chosen as the target from the inventory.
2. **Prepare directory** — Create `/opt/<service>` on the node via SSH.
3. **Deploy via Ansible** — Playbooks from `~/homelab-iac/playbooks/<service>.yml` push the service configuration.
4. **Start service** — Use **OpenRC** (Alpine's init system) to start and enable the service.
5. **Verify** — Health check and log review confirm the service is running.

### Sandbox Reset Tooling

Recent commits have added a **`reset_sandbox`** tool specifically for this node's immutable overlayroot pattern:

- **Commit `e6c5a74`:** Added `reset_sandbox` as a verified tool for immutable overlayroot reset — this reverts the RAM filesystem to a clean state after task execution.
- **Commit `3aa41d3`:** Wired `reset_sandbox` to pass `homelab-iac/inventory.ini` and verify boot timestamp changes, ensuring the node truly rebooted to a clean state.
- **Commit `e79e263`:** Added `reset_sandbox` to the **mutating tools confirmation gate**, requiring explicit operator approval before the sandbox is reset.

### Task Execution & Watchdog

- **Commit `5bd72a6`:** A **180-second background hang-watchdog** is wired into task heartbeats and the ticket engine. If a task on `worker-01` stops sending heartbeats for 180 seconds, the watchdog triggers and the ticket engine is notified.
- **Commit `4cea7fc`:** Hardened `create_tool` with fence/think stripping and syntax retry logic, improving reliability of tool creation on the node.

---

## Data Flow Summary

```
Control Plane (Ansible / homelab-iac)
  │
  ├─ SSH ──► worker-01 (192.168.1.196)
  │            │
  │            ├─ Executes task in RAM
  │            ├─ Sends heartbeats (180s watchdog)
  │            └─ reset_sandbox reverts to clean state
  │
  └─ Telemetry ──► Inventory / Ticket Engine
```

---

## Key Takeaways

- `worker-01` is a **stateless, diskless Pi 4** — ideal for ephemeral task execution where persistence is unnecessary.
- It uses **OpenRC**, not systemd, for service management.
- The **`reset_sandbox`** tool ensures clean state between tasks, gated behind operator confirmation.
- The **180s hang-watchdog** provides automated failure detection for long-running tasks.
- No services are defined for this node in `profile_infra.yaml` — it is purely a compute target, not a service host.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:29 PM EST.*
