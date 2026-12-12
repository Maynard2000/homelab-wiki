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

1. **PXE Boot:** On power-on, the Pi 4's ROM-based PXE bootloader broadcasts a DHCP request on `eth0`. A PXE server on the network responds with a boot image.
2. **RAM Disk Load:** The node downloads a minimal boot image (initramfs) over the network. The entire root filesystem is loaded into RAM — no SD card or USB storage is required.
3. **OpenRC Init:** Alpine Linux uses **OpenRC** as its init system (not systemd). Services are managed via OpenRC runlevels and `/etc/init.d/` scripts.
4. **Ephemeral Lifecycle:** Because the root filesystem lives only in RAM, all state is lost on reboot. The node is a clean slate every boot cycle.

### Network Identity

- **IP Address:** `192.168.1.196`
- **Interface:** `eth0` at 1000 Mb/s (gigabit Ethernet)
- **MAC Address:** `dc:a6:32:4e:56:be`
- **Driver:** `bcmgenet` (Broadcom Gigabit Ethernet, native to Pi 4)

### Role in the Cluster

`worker-01` is a **bare compute target**. Unlike other nodes in the homelab — such as `agx-orin` (which runs Qdrant, Raphael-RAG, and llama-server) or `maynard-Z170N-Gaming-5` (which runs llama-server with qwen2.5-coder-7b) — `worker-01` has **no registered services, no defined roles, and no persistent daemons** in `profile_infra.yaml`. It is provisioned on demand for transient workloads.

### Deployment Model

Per the homelab's **Service Bringup SOP** (runbook), deploying work to a node like `worker-01` follows this pattern:

1. **Select the node** from the inventory (`worker-01` is listed as a valid target).
2. **Prepare a directory** on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible playbooks** from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start the service** using OpenRC (since this is Alpine, not systemd).
5. **Verify** via health checks and log review.
6. **Rollback** if issues arise — trivially easy on a diskless node, since a reboot returns it to a clean state.

### Data Flow & Integration

Since `worker-01` runs no persistent services, it does not expose any ports or participate in ongoing data flows. When provisioned for a task, it would:

- Receive workloads via SSH (Ansible push or manual invocation).
- Communicate results back to the control plane or other cluster nodes.
- Discard all state on reboot.

---

## Key Differences from Other Cluster Nodes

| Node | Role | Persistent Services |
|---|---|---|
| `worker-01` (`192.168.1.196`) | Diskless worker | None |
| `agx-orin` | Edge AI worker | Qdrant, Raphael-RAG, llama-server |
| `maynard-Z170N-Gaming-5` | Fast tactician | llama-server (qwen2.5-coder-7b) |

`worker-01` is the most minimal node in the cluster — no GPU, no storage, no services. Its value is in providing clean, disposable compute cycles without the overhead of maintaining a persistent OS.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **PXE** | Preboot Execution Environment | The network boot protocol that allows `worker-01` to start without any local storage. PXE is how diskless nodes get their initial boot image. |
| **RAM** | Random Access Memory | `worker-01`'s entire OS lives in RAM. This makes it fast but ephemeral — all state is lost on power cycle. |
| **OS** | Operating System | Alpine Linux is the minimal OS loaded into RAM on this node. |
| **MAC** | Media Access Control | The hardware address (`dc:a6:32:4e:56:be`) uniquely identifies `worker-01` on the local network, used by DHCP for IP assignment. |
| **DHCP** | Dynamic Host Configuration Protocol | Assigns IP addresses to nodes on boot. `worker-01` relies on DHCP to get `192.168.1.196`. |
| **IaC** | Infrastructure as Code | The homelab uses `profile_infra.yaml` and Ansible playbooks to define and deploy infrastructure declaratively. |
| **SOP** | Standard Operating Procedure | The Service Bringup SOP defines the repeatable steps for deploying services to any node, including `worker-01`. |
| **GPU** | Graphics Processing Unit | `worker-01` has no GPU detected, unlike `agx-orin` (Jetson Orin) or `maynard` (GTX 1080 Ti). |
| **PCI** | Peripheral Component Interconnect | A bus standard for expansion cards. The Pi 4 has no PCI bus, so no add-in cards are possible. |
| **SOC** | System on a Chip | The integrated circuit design of the Pi 4 (Broadcom BCM2711), combining CPU, GPU, and I/O on a single chip. |
| **aarch64** | ARM 64-bit

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:10 AM EST.*
