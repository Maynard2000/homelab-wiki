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
2. **TFTP Fetch:** The node retrieves a bootloader/payload (e.g., `start4.elf` for the Pi 4's custom bootloader chain) via TFTP.
3. **Kernel + Initrd Load:** The Alpine Linux aarch64 kernel and initial ramdisk are fetched over the network. The initrd mounts a compressed root filesystem (squashfs or similar) into a **tmpfs** (RAM-backed filesystem).
4. **RAM-Only Operation:** The entire OS runs in memory. No writes persist to local storage. On reboot or power loss, the node returns to a clean slate.

### Role in the Cluster

`worker-01` is a **transient compute target**. Unlike persistent nodes in the cluster (e.g., `agx-orin` running Qdrant, Raphael-RAG, and llama-server; or `maynard-Z170N-Gaming-5` running inference with a GTX 1080 Ti), `worker-01` has **no registered services, no defined roles, and no persistent daemons** in `profile_infra.yaml`. It is provisioned on demand — likely for burst workloads, CI tasks, or ephemeral testing.

### Service Deployment (If Provisioned)

Per the homelab's **Service Bringup SOP**, any service deployed to `worker-01` would follow this flow:

1. **Select Node:** Identify `worker-01` as the target (from the node inventory).
2. **Prepare Directory:** Create a service directory (e.g., `/opt/<service>`).
3. **Deploy via Ansible:** Use playbooks from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start Service:** Enable and start using **OpenRC** (Alpine's init system, not systemd).
5. **Verify:** Run health checks, review logs, and commit changes to `homelab-iac`.

### Network Wiring

- **IP:** `192.168.1.196` (assigned via DHCP/PXE)
- **Interface:** `eth0` at 1 Gb/s — full gigabit Ethernet via the Pi 4's onboard port
- **DNS:** Resolves through the cluster's Pi-hole (port 53)
- **SSH:** Standard SSH access for provisioning and management

---

## Key Differences from Persistent Nodes

| Aspect | `worker-01` | Persistent Nodes (e.g., `agx-orin`) |
|---|---|---|
| **Storage** | RAM only, no persistence | Persistent OS on disk |
| **Services** | None registered | Qdrant, RAG, llama-server |
| **Init System** | OpenRC | systemd |
| **Use Case** | Ephemeral/burst compute | Always-on inference & data |
| **Drift Tracking** | N/A (no defined state) | `defined` vs `detected` drift |

---

## Recent Cluster Context

Recent commits in the homelab IaC repo show active development around:

- **Harness state machine:** Refactored to a 4-phase model (PLAN → VALIDATE → EXECUTE → UPDATE_STATE)
- **RAG sync:** Incremental sync now sends deleted document paths; OtterWiki included in sync_rag and Qdrant sync on every commit
- **Watchdog hardening:** 2-stage stall abort, ticket dedup, max-seq IDs, and secret redaction

These changes affect the cluster's AI/automation layer (primarily on `agx-orin` and `maynard-Z170N-Gaming-5`), not `worker-01` directly, but they define the orchestration environment that could provision this node on demand.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **PXE** | Preboot Execution Environment | The network boot protocol that lets `worker-01` start without any local storage — the foundation of its diskless operation. |
| **TFTP** | Trivial File Transfer Protocol | Lightweight protocol used during PXE to fetch the bootloader and kernel files over the network. |
| **DHCP** | Dynamic Host Configuration Protocol | Assigns the IP address (192.168.1.196) and boot server info during PXE boot. |
| **RAM** | Random Access Memory | `worker-01`'s only storage — the entire OS runs here, meaning all data is lost on reboot. |
| **tmpfs** | Temporary File System | A RAM-backed filesystem used to mount the root filesystem in diskless setups. |
| **squashfs** | Squash Filesystem | A compressed filesystem often used in initrd/netboot to pack the root filesystem into a small image. |
| **IaC** | Infrastructure as Code | The homelab uses `profile_infra.yaml` and Ansible playbooks to define and deploy infrastructure declaratively. |
| **OpenRC** | Open Run Control | Alpine Linux's init system — manages services on `worker-01` (unlike systemd on other nodes). |
| **CI** | Continuous Integration | A likely use case for `worker-01` — ephemeral compute for running test pipelines. |
| **RAG** | Retrieval-Augmented Generation | The cluster's AI pattern (

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:39 AM EST.*
