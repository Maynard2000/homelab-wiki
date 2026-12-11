# Node Deep-Dive: `worker-01` (`192.168.1.196`)

## Overview

`worker-01` is a Raspberry Pi 4 Model B (Rev 1.1) operating as a **diskless worker node** in the homelab cluster. It runs a transient, RAM-only Alpine Linux environment with no persistent OS on local storage. The node boots entirely from the network, loads its root filesystem into RAM, and operates as a short-lived compute resource. It is reachable at **192.168.1.196**.

---

## What Is Installed / Configured

`worker-01` runs a **diskless Alpine Linux RAM netboot** environment. There is no persistent OS on local storage. The node boots via PXE, loads its root filesystem into RAM, and operates as a transient compute resource.

| Layer | Status |
|---|---|
| **Hardware** | Raspberry Pi 4 Model B Rev 1.1 |
| **Network** | `eth0` up at 1000 Mb/s |
| **Storage** | No block devices — RAM only |
| **OS** | Alpine Linux (aarch64), diskless |
| **Init** | OpenRC (Alpine default) |

No persistent services, containers, or daemons are configured on this node. It is a bare compute target provisioned on demand.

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

---

## Notable Observations

- **CPU is throttled.** The current clock (1100 MHz) is well below the 1500 MHz maximum. This is typical of Raspberry Pi thermal throttling or power-supply limitations. Under sustained load, the Pi 4 may downclock further to stay within safe operating temperatures.
- **Diskless by design.** The absence of block devices is intentional, not a fault. This node is meant to be ephemeral — boot, compute, and tear down.
- **No drift.** Per `profile_infra.yaml`, the node's defined roles and detected state are in sync. There are no configuration gaps between what the operator intends and what the machine actually runs.

---

## How It Fits Into the Cluster

`worker-01` is a lightweight, on-demand compute node. Unlike the cluster's heavier nodes — `agx-orin` (which runs Qdrant, Raphael-RAG, and llama-server) or `maynard-Z170N-Gaming-5` (which runs bare-metal inference with a GTX 1080 Ti) — `worker-01` carries no standing services. Its role is to be provisioned when extra compute is needed, then released.

### Cluster Context (Key Nodes)

| Node | IP | Primary Role |
|---|---|---|
| `agx-orin` | *(see inventory)* | Tier-2 deep strategist, edge AI |
| `maynard-Z170N-Gaming-5` | *(see inventory)* | Tier-1 fast tactician, inference |
| `worker-01` | `192.168.1.196` | Diskless ephemeral worker |

### Deployment & Wiring

- **Boot path:** PXE → network boot → Alpine Linux initramfs loaded into RAM → OpenRC init.
- **No systemd units.** Alpine uses OpenRC, and since this node is diskless, no persistent service units are installed.
- **Ansible provisioning:** Per the service bring-up SOP in `homelab-iac`, any service deployed to `worker-01` would follow the standard playbook path: `~/homelab-iac/playbooks/<service>.yml`, targeting the node via its inventory entry.
- **No standing ports.** Since no services are configured, no ports are open beyond what the base Alpine netboot image exposes (typically SSH on port 22 during an active session).

### Data Flow

When `worker-01` is in use, it would receive workloads from the cluster orchestrator (Ansible playbooks pushed from the control node), execute them in RAM, and return results. Because the filesystem is ephemeral, all state is lost on reboot — making this node ideal for stateless batch jobs, CI tasks, or short-lived experiments.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **PXE** | Preboot Execution Environment | The network boot protocol that lets `worker-01` start without any local storage. PXE sends a boot request over the network, receives an IP and boot image, and loads the OS entirely into RAM. |
| **RAM** | Random-Access Memory | `worker-01`'s entire filesystem lives here. No data persists after power-off — this is by design for ephemeral workloads. |
| **OS** | Operating System | Alpine Linux, a minimal distribution ideal for container hosts and diskless nodes. Chosen for its small footprint and security posture. |
| **IaC** | Infrastructure as Code | The homelab uses Ansible playbooks and `profile_infra.yaml` to define node intent. `worker-01`'s configuration is declared in code, not manually configured. |
| **SOC** | System on a Chip | The integrated circuit that contains the CPU, memory controller, and peripherals on a single board. The Pi 4's SOC is the Broadcom BCM2711. |
| **MAC** | Media Access Control | A unique hardware identifier for the network interface (`dc:a6:32:4e:56:be`). Used by DHCP and PXE to identify this specific Pi during boot. |
| **CI** | Continuous Integration | Automated build/test pipelines. `worker-01`'s ephemeral nature makes it well-suited for CI sandbox tasks where isolation and clean-slate execution matter. |
| **SSH** | Secure Shell | The protocol used to remotely access and provision the node. Standard port 22 during active sessions. |
| **OpenRC** | Open Run Command | Alpine Linux's init system, analogous to systemd but lighter. Manages service startup on this node (though no persistent services are currently configured). |
| **Drift** | Configuration Drift | The gap between defined intent (`profile_infra.yaml`) and detected reality. `worker-01` shows zero drift — its live state matches the declared configuration. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:07 AM EST.*
