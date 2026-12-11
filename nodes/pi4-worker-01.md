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

- **CPU is throttled.** The current clock (1100 MHz) is well below the 1500 MHz maximum. This is typical for a Pi 4 under thermal or power constraints and limits sustained compute throughput.
- **No persistent storage.** All writes go to RAM and are lost on reboot. This makes the node ideal for stateless workloads but unsuitable for anything requiring durability.
- **No GPU.** All compute is CPU-bound on ARM cores. Heavy inference or parallel workloads will be slow compared to the `agx-orin` or `maynard-Z170N-Gaming-5` nodes.

---

## How It Is Deployed & Wired Together

### Boot & Network Flow

1. **PXE Boot:** On power-on, `worker-01` broadcasts a DHCP request. Pi-hole (running on the `pihole` node) handles DNS; a PXE/TFTP server serves the Alpine netboot image.
2. **RAM Load:** The kernel and initramfs load into RAM. Alpine's `modloop` mechanism mounts the root filesystem from a compressed image in memory.
3. **OpenRC Init:** Alpine uses OpenRC (not systemd) as its init system. Services are managed via `rc-service` and `rc-update`.
4. **Ephemeral Lifecycle:** The node has no persistent state. Any workloads deployed are transient and vanish on reboot.

### Role in the Cluster

`worker-01` is a lightweight, stateless compute node. Unlike the `agx-orin` (which runs Qdrant on port `6333`, raphael-rag on port `8002`, and llama-server on port `8080`) or the `maynard-Z170N-Gaming-5` (which runs llama-server on port `8080` with `qwen2.5-coder-7b`), `worker-01` does not host any registered services in `profile_infra.yaml`. It serves as a general-purpose worker for tasks that do not require persistence or GPU acceleration.

### Service Deployment (SOP)

Per the homelab's **Service Bringup SOP**, deploying a service to `worker-01` would follow these steps:

1. **Select Node:** Confirm `worker-01` is the target.
2. **Prepare Directory:** Create the service directory (e.g., `/opt/<service>`).
3. **Deploy via Ansible:** Use playbooks from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start Service:** Enable and start using OpenRC (`rc-service <name> start`, `rc-update add <name> default`).
5. **Verify:** Run health checks, review logs, and commit changes to `homelab-iac`.

### Data Flow

Since `worker-01` runs no persistent services, it does not appear in the RAG sync pipeline (which syncs to Qdrant on `agx-orin:6333`) or the inference pipeline (llama-server on `agx-orin:8080` or `maynard-Z170N-Gaming-5:8080`). Any data processed on `worker-01` is ephemeral.

---

## Cluster Context: Key Nodes at a Glance

| Node | IP | Primary Role |
|---|---|---|
| `agx-orin` | (see inventory) | Tier-2 deep strategist, edge AI, Qdrant + RAG + LLM |
| `maynard-Z170N-Gaming-5` | (see inventory) | Tier-1 fast tactician, bare-metal inference (GTX 1080 Ti) |
| `worker-01` | `192.168.1.196` | Diskless stateless worker, transient compute |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **PXE** | Preboot Execution Environment | The protocol `worker-01` uses to boot from the network instead of local storage. Without PXE, a diskless node cannot start. |
| **RAM** | Random Access Memory | `worker-01`'s only "storage." All data is volatile — lost on power-off. This defines the node as ephemeral. |
| **TFTP** | Trivial File Transfer Protocol | The lightweight protocol typically used alongside PXE to serve boot images to diskless clients. |
| **DHCP** | Dynamic Host Configuration Protocol | Assigns IP addresses to nodes on boot. `worker-01` relies on DHCP to get `192.168.1.196` and locate the boot server. |
| **OpenRC** | Open Run Command | Alpine Linux's init system (replaces systemd). Manages service startup/shutdown on `worker-01`. |
| **IaC** | Infrastructure as Code | The homelab uses Ansible playbooks and `profile_infra.yaml` to define node state declaratively. `worker-01`'s configuration lives in these files. |
| **SOP** | Standard Operating Procedure | The documented runbook (`service-bringup-sop.md`) that governs how services are deployed across nodes, including `worker-01`. |
| **RAG** | Retrieval-Augmented Generation | The pipeline that syncs documents to Qdrant on `agx-orin`. `worker-01` is not part of this pipeline due to its ephemeral nature. |
| **KV-cache** | Key-Value Cache | In LLM inference, a memory structure storing attention keys/values. Relevant when comparing nodes: `worker-01` lacks GPU

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:38 AM EST.*
