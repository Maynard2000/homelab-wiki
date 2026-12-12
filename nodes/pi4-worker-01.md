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
2. **RAM Load:** The Alpine Linux netboot image is downloaded over the network and loaded entirely into RAM. No data is written to local storage.
3. **OpenRC Init:** Alpine's default init system (OpenRC) starts a minimal environment — networking, SSH, and any on-demand workloads.
4. **Transient Lifecycle:** When the node's task completes or it is decommissioned, the RAM filesystem is lost. The node returns to a clean state on next boot.

### Role in the Cluster

`worker-01` is **not registered** in `profile_infra.yaml` as a persistent node with defined roles or services. Unlike `agx-orin` (tier-2-deep-strategist, edge-ai-worker) or `maynard-Z170N-Gaming-5` (tier-1-fast-tactician, bare-metal-inference), `worker-01` has no standing role assignment. It functions as an **ephemeral compute target** — provisioned on demand for burst workloads, CI jobs, or testing, then discarded.

### Service Deployment (On-Demand)

When `worker-01` is needed for a task, services are deployed following the homelab's **Service Bringup SOP**:

1. **Select Node:** The operator designates `worker-01` as the target.
2. **Prepare Directory:** A service directory is created (e.g., `/opt/<service>`).
3. **Deploy via Ansible:** Playbooks from `~/homelab-iac/playbooks/` push the service configuration.
4. **Start & Enable:** The service is started using OpenRC (Alpine's init system, not systemd).
5. **Verify & Commit:** Health checks confirm operation; changes are committed to the `homelab-iac` repository.

### Network Wiring

- **IP Address:** `192.168.1.196`
- **Interface:** `eth0` at 1000 Mb/s (Gigabit Ethernet via `bcmgenet` driver)
- **DNS/DHCP:** Provided by `pihole-FTL` (port 53) running on the `pihole` node, which also serves as the network's DNS resolver and DHCP server.
- **SSH:** Standard SSH access for Ansible provisioning and operator interaction.

---

## Key Differences from Persistent Nodes

| Aspect | `worker-01` | Persistent Nodes (e.g., `agx-orin`) |
|---|---|---|
| **Storage** | RAM only, no persistence | Persistent OS on disk |
| **Services** | None standing; on-demand only | Defined services with systemd units |
| **Profile** | Not in `profile_infra.yaml` | Registered with roles & drift tracking |
| **Init System** | OpenRC | systemd (on Debian/Ubuntu nodes) |
| **Lifecycle** | Ephemeral — resets on reboot | Long-running, stateful |

---

## Recent Cluster Context

Recent commits in the homelab repository show active development around the AI/agent harness and RAG pipeline, but none of these changes directly affect `worker-01`:

- **Harness refactoring:** A 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) was extracted, and tool safety invariants were synced with `harness_policy.MUTATING_TOOLS`.
- **RAG sync improvements:** `sync_rag` now includes OtterWiki and sends deleted document paths during incremental syncs to Qdrant.
- **Watchdog hardening:** 2-stage stall abort, ticket deduplication, and secret redaction were added.

These changes run on the AI-serving nodes (`agx-orin`, `maynard-Z170N-Gaming-5`), not on `worker-01`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **PXE** | Preboot Execution Environment | The network boot protocol that allows `worker-01` to load an OS without any local storage. It's how diskless nodes come to life. |
| **DHCP** | Dynamic Host Configuration Protocol | Assigns IP addresses to nodes on boot. `worker-01` gets `192.168.1.196` via DHCP from `pihole-FTL`. |
| **RAM** | Random-Access Memory | `worker-01`'s only "storage" — everything runs in volatile memory. Rebooting wipes the node clean. |
| **OS** | Operating System | The software layer (Alpine Linux) that manages hardware and runs services. |
| **SSH** | Secure Shell | Encrypted remote access protocol used for Ansible provisioning and operator login. |
| **IaC** | Infrastructure as Code | The practice of defining infrastructure (nodes, services, configs) in version-controlled files like `profile_infra.yaml`. |
| **CI** | Continuous Integration | Automated testing/build pipelines. `worker-01` could serve as an ephemeral CI sandbox. |
| **RAG** | Retrieval-Augmented Generation | An AI pattern where a model retrieves relevant documents before generating answers. Recent commits improved RAG sync to Qdrant. |
| **DNS** | Domain Name System | Translates hostnames to IP addresses. `pihole-FTL` handles DNS for the network. |
| **MAC** | Media Access Control | A hardware-unique network address (`dc:a6

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:29 PM EST.*
