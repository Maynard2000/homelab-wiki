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
- **No persistent storage.** The absence of block devices confirms the node is fully diskless. All state is ephemeral and lost on reboot.

---

## Services & Components

`worker-01` does **not** appear in `profile_infra.yaml` with defined services. Unlike `agx-orin` (which runs `qdrant`, `raphael-rag`, and `llama-server`) or `pihole` (which runs `pihole-FTL` and `caddy`), `worker-01` has no persistent service definitions. It functions as a **bare worker** — available for task execution rather than hosting long-running daemons.

Its role in the cluster is as a **transient compute target** for workloads dispatched by the orchestration layer.

---

## Deployment & Wiring

### Boot & Network Flow

1. **PXE Boot:** The Pi 4 netboots via PXE. The `pihole` node serves as the **PXE boot server** (defined role in `profile_infra.yaml`), delivering the Alpine Linux aarch64 netboot image over the network.
2. **RAM Root:** The kernel and initramfs load into RAM. OpenRC initializes the base system. No overlay or persistent root is configured by default.
3. **Network:** `eth0` comes up via DHCP on the `192.168.1.0/24` segment, obtaining `192.168.1.196`. DNS resolution is handled by `pihole` (port 53).

### Sandbox Reset (`reset_sandbox`)

Recent commits added a **verified `reset_sandbox` tool** (commits `e6c5a74`, `3aa41d3`, `e79e263`) that leverages the diskless nature of this node:

- **Immutable overlayroot reset:** The tool resets the node to a clean state by exploiting the RAM-only filesystem — a reboot returns the node to its pristine boot image.
- **Inventory-aware:** The tool passes `homelab-iac/inventory.ini` and verifies the boot timestamp changed, confirming a true reset occurred.
- **Confirmation gate:** `reset_sandbox` is registered in the **mutating tools confirmation gate** (commit `e79e263`), requiring explicit approval before execution.

### Task Execution & Watchdog

- **Background hang-watchdog:** A 180-second watchdog is wired into task heartbeats and the ticket engine (commit `5bd72a6`). If a dispatched task on `worker-01` stops sending heartbeats for 180 seconds, the watchdog flags it.
- **Tool hardening:** The `create_tool` fence/think stripping and syntax retry logic (commit `4cea7fc`) ensures that tasks dispatched to this node are cleanly formatted before execution.

### Service Bringup SOP

Per the **service bringup runbook** (`service-bringup-sop.md`), if a persistent service is ever needed on `worker-01`:

1. Select the node (`worker-01` is listed as a valid target).
2. Create a service directory (e.g., `/opt/<service>`).
3. Deploy via Ansible playbooks from `~/homelab-iac/playbooks/<service>.yml`.
4. Start and enable using **OpenRC** (Alpine's init system, not systemd).
5. Verify with health checks and log review.

---

## Data Flow Summary

```
pihole (PXE/DNS) ──netboot──▶ worker-01 (RAM boot)
                                    │
                                    ▼
                            OpenRC init, eth0 up
                                    │
                                    ▼
                            Task dispatch + heartbeat
                            (180s hang-watchdog)
                                    │
                                    ▼
                            reset_sandbox → reboot
                            (clean slate, no persistence)
```

---

## Key Takeaways

- `worker-01` is intentionally **stateless** — no services, no persistent storage, no drift.
- It is a **utility node** for ephemeral compute, not a service host.
- The `reset_sandbox` tool makes it safe to run untrusted or experimental workloads, since a single reboot guarantees a clean environment.
- The 180-second hang-watchdog provides observability into task health without requiring persistent agents on the node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:59 PM EST.*
