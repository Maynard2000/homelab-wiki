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

1. **PXE Boot:** On power-on, the Pi 4's ROM-based PXE bootloader broadcasts a DHCP request on `eth0`. A DHCP server (typically Pi-hole or a dedicated DHCP service on the cluster) assigns IP **192.168.1.196** and points the node to a PXE boot server.
2. **TFTP Fetch:** The node retrieves a boot image (kernel + initramfs) via TFTP from the boot server.
3. **RAM Root:** The initramfs loads the Alpine Linux root filesystem entirely into RAM. No disk is mounted or written to — this is confirmed by the hardware probe showing zero block devices.
4. **OpenRC Init:** Alpine's default init system (OpenRC) starts a minimal environment. No persistent services are enabled.

### Role in the Cluster

`worker-01` is a **transient compute target**. Unlike the cluster's primary nodes — `agx-orin` (tier-2-deep-strategist, edge-ai-worker) or `maynard-Z170N-Gaming-5` (tier-1-fast-tactician, bare-metal-inference) — `worker-01` carries no defined roles, no registered services, and no persistent state. It exists to be provisioned on demand for short-lived workloads.

### Service Deployment (When Needed)

When a workload is assigned, the standard service bring-up SOP applies:

1. **Select Node:** `worker-01` is chosen as the target.
2. **Prepare Directory:** Create the service directory (e.g., `/opt/<service>`).
3. **Deploy via Ansible:** Use playbooks from `~/homelab-iac/playbooks/<service>.yml` to push the service configuration.
4. **Start Service:** Enable and start using OpenRC (Alpine's init system, not systemd).
5. **Verify & Rollback:** Health-check, review logs, rollback if needed.

### Network Wiring

| Interface | Detail |
|---|---|
| **IP** | `192.168.1.196` |
| **MAC** | `dc:a6:32:4e:56:be` |
| **Link Speed** | 1000 Mb/s (gigabit) |
| **Driver** | `bcmgenet` (Broadcom Gigabit Ethernet) |

The node sits on the same subnet as the rest of the cluster. DNS resolution is handled cluster-wide by Pi-hole (`pihole-FTL` on port 53).

---

## Key Differences from Persistent Nodes

| Aspect | `worker-01` | `agx-orin` |
|---|---|---|
| **Storage** | RAM only (diskless) | Persistent OS |
| **Init System** | OpenRC | systemd |
| **Services** | None persistent | qdrant, raphael-rag, llama-server |
| **State** | Ephemeral — wiped on reboot | Persistent across reboots |
| **Role** | On-demand compute | Tier-2 AI/edge worker |

---

## Recent Cluster Context

Recent commits in the homelab-iac repository focus on harness hardening and RAG pipeline improvements — not on `worker-01` specifically. Notable changes include:

- **4-phase state machine refactor** (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) in the harness
- **2-stage stall abort** and ticket deduplication in the watchdog system
- **Incremental RAG sync** now sends deleted document paths and includes OtterWiki in sync targets

These changes affect the cluster's AI orchestration layer (primarily `agx-orin` and `maynard-Z170N-Gaming-5`) rather than `worker-01`'s diskless provisioning.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **PXE** | Preboot Execution Environment | The protocol `worker-01` uses to boot from the network with no local storage. Without PXE, a diskless node cannot start. |
| **TFTP** | Trivial File Transfer Protocol | The lightweight protocol used during PXE to fetch the boot image (kernel + initramfs) before the full OS loads. |
| **DHCP** | Dynamic Host Configuration Protocol | Assigns the IP address (192.168.1.196) and provides PXE boot server information during the initial network handshake. |
| **RAM** | Random Access Memory | `worker-01`'s entire root filesystem lives here. All data is lost on reboot — this is by design for a diskless node. |
| **IaC** | Infrastructure as Code | The `homelab-iac` repository and `profile_infra.yaml` define node intent, roles, and services declaratively. |
| **RAG** | Retrieval-Augmented Generation | The cluster's AI pipeline (sync_rag, Qdrant) that `worker-01` could serve as compute for, though it currently has no persistent role. |
| **SOP** | Standard Operating Procedure | The documented service bring-up process (select node → deploy → verify → commit) that applies when provisioning `worker-01`. |
| **MAC** | Media Access Control | The hardware address (`dc:a6:32:4e:56:be`) used by DHCP to identify and assign an IP to this specific Pi 4. |
| **DNS** | Domain Name System | Resolved cluster-wide by Pi-hole (`pihole-FTL` on port 53), available to `

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:41 PM EST.*
