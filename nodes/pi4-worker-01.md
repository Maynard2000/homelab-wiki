# Node Deep-Dive: `worker-01` (`192.168.1.196`)

## Overview

`worker-01` is a Raspberry Pi 4 Model B (Rev 1.1) operating as a **diskless worker node** in the homelab cluster. It was recently renamed from `pi4-worker-01` to `worker-01` across telemetry metadata, triage, and inventory (commit `da25942`). The node is reachable at **192.168.1.196** and runs a transient, RAM-only Alpine Linux environment with no persistent OS on local storage.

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

---

## How It Is Deployed & Wired Together

### Inventory & IaC Declaration

The node's hardware profile is declared in `homelab-iac/hardware/pi4-worker-01.yaml` and feeds into the lab's topology visualization and telemetry pipeline. The node is registered in `homelab-iac/inventory.json` and referenced by `profile_infra.yaml` for role and service definitions.

### Recent Tooling & Automation

Recent commits have hardened the node's operational tooling:

- **`reset_sandbox` tool** (commits `e6c5a74`, `3aa41d3`, `e79e263`): A verified tool for immutable overlayroot reset. It passes `homelab-iac` `inventory.ini` and verifies boot timestamp changes to confirm a clean reset. This tool is now gated behind a mutating-tools confirmation gate.
- **Hang-watchdog** (commit `5bd72a6`): A 180-second background hang-watchdog is wired into task heartbeats and the ticket engine, ensuring stuck tasks on worker nodes are detected and escalated.
- **Tool hardening** (commit `4cea7fc`): Fence/think stripping and syntax retry logic was hardened for tool creation, improving reliability of automated tooling across nodes.

### Service Bring-Up SOP

Per the service bring-up runbook (`homelab-iac/docs/runbooks/service-bringup-sop.md`), deploying services to `worker-01` follows this flow:

1. **Select node** — `worker-01` is listed as a valid target alongside `orin`, `appliance`, and others.
2. **Prepare directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — Use playbooks from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start & enable** — Use OpenRC (Alpine's init system) to start and enable the service.
5. **Verify** — Health check, log review, and rollback if needed.

### Data Flow

```
PiHole (DNS/PXE) ──netboot──▶ worker-01 (RAM boot)
                                    │
                                    ▼
                            Ansible playbook deploy
                                    │
                                    ▼
                            OpenRC service start
                                    │
                                    ▼
                            Heartbeat → ticket engine
                            (180s hang-watchdog)
```

The PiHole node acts as the PXE boot server, enabling `worker-01` to netboot. Once running, Ansible manages service deployment, and the hang-watchdog ensures task-level reliability.

---

## Cluster Context

`worker-01` is one of several nodes in the homelab. Key peers include:

| Node | Role |
|---|---|
| `agx-orin` | Tier-2 deep strategist, edge AI |
| `maynard-Z170N-Gaming-5` | Tier-1 fast tactician, inference |
| `worker-01` | Diskless worker node |

The node carries no defined services in `profile_infra.yaml` currently — it operates as an on-demand compute resource provisioned via Ansible when workloads require it.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:13 AM EST.*
