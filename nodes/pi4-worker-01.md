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

## How It Is Deployed & Wired Together

### Boot & Provisioning Flow

1. **PXE Boot:** On power-on, the Pi 4's ROM-based PXE bootloader broadcasts a DHCP request on `eth0`. A PXE server on the LAN responds with a boot image (typically an Alpine Linux netboot image for aarch64).
2. **RAM Disk Loading:** The kernel and initramfs are downloaded over the network and loaded entirely into RAM. No root filesystem is written to any local storage — the node is ephemeral by design.
3. **OpenRC Init:** Alpine uses **OpenRC** as its init system (not systemd). Services are managed via OpenRC runlevels and `/etc/init.d/` scripts.
4. **On-Demand Workloads:** Because the node has no persistent state, workloads are pushed to it as needed — typically via SSH from a control node using Ansible playbooks from the `homelab-iac` repository.

### Cluster Registration

Per the service bring-up SOP, `worker-01` is a recognized node in the homelab inventory alongside `agx-orin`, `appliance`, and others. When a service is assigned to this node, the standard workflow is:

- **Prepare Directory:** Create the service directory on the node (e.g., `/opt/<service>`).
- **Deploy Service:** Use Ansible playbooks (e.g., `~/homelab-iac/playbooks/<service>.yml`) to push configuration and binaries.
- **Start Service:** Enable and start using OpenRC.
- **Verify & Commit:** Health-check the service, review logs, then commit changes to `homelab-iac`.

### Current State

As of the latest `profile_infra.yaml` snapshot, `worker-01` has **no defined roles, no registered services, and no loaded models**. It is a clean, unprovisioned compute target. The heavier workloads in this homelab run on:

| Node | IP | Key Services |
|---|---|---|
| `agx-orin` | (see inventory) | Qdrant (`:6333`), raphael-rag (`:8002`), llama-server (`:8080`) |
| `maynard-Z170N-Gaming-5` | (see inventory) | llama-server (`:8080`) |

`worker-01` stands apart as a **blank-slate node** — ready to accept workloads but currently idle.

---

## Notable Observations

- **CPU is throttled.** The current clock (1100 MHz) is well below the 1500 MHz maximum. This is typical for Raspberry Pi 4 thermal management — the SoC downclocks to stay within safe temperature bounds. If sustained high-CPU workloads are assigned to this node, ensure adequate cooling (heatsink or fan) to allow the CPU to maintain its full 1500 MHz.
- **No storage means no swap.** All processes compete for the same RAM pool. Memory capacity was not reported in probe data, so verify total RAM before assigning memory-intensive tasks.
- **Ephemeral by design.** Any state — logs, downloaded files, database writes — is lost on reboot. This makes `worker-01` ideal for stateless batch jobs, CI runners, or short-lived test environments, but unsuitable for databases or services requiring persistence.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **PXE** | Preboot Execution Environment | The network boot protocol that lets `worker-01` start without any local storage. PXE is how diskless nodes get their OS image over the network. |
| **RAM** | Random-Access Memory | `worker-01`'s entire filesystem and workload runtime lives in RAM. No data survives a power cycle. |
| **SoC** | System on a Chip | The Pi 4's BCM2711 is a single chip integrating CPU, GPU, network, and I/O — relevant for understanding thermal throttling behavior. |
| **DHCP** | Dynamic Host Configuration Protocol | The first network step in PXE boot — the node requests an IP address before it can download its boot image. |
| **IaC** | Infrastructure as Code | The `homelab-iac` repository defines all node configurations declaratively. `worker-01`'s state (or lack thereof) is tracked in `profile_infra.yaml`. |
| **OpenRC** | Open Runtime Community | Alpine Linux's init system. Unlike systemd (used on most other homelab nodes), OpenRC manages services via runlevel scripts in `/etc/init.d/`. |
| **MAC** | Media Access Control | The hardware address (`dc:a6:32:4e:56:be`) of `eth0`, used by DHCP and PXE to identify this specific Pi on the network. |
| **CI** | Continuous Integration | A likely use case for `worker-01` — ephemeral, stateless nodes are well-suited for running disposable build/test pipelines. |
| **SOP** | Standard Operating Procedure | The documented runbook (`service-bringup-sop.md`) that governs how services are deployed to nodes like `worker-01`. |
| **aarch64** | ARM 64-bit Architecture | The CPU instruction set of the Pi 4's Cortex-A72. All software on this node must be compiled for aarch64. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:55 AM EST.*
