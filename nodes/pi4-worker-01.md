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
2. **RAM Load:** The kernel and initial root filesystem are downloaded over the network and loaded entirely into RAM. No data is written to local storage.
3. **OpenRC Init:** Alpine's OpenRC init system starts the minimal environment. Because no persistent services are defined, the node comes up as a clean, ephemeral shell.
4. **Ephemeral Lifecycle:** When the node shuts down or reboots, all state is lost. This makes `worker-01` ideal for stateless, disposable workloads.

### Role in the Cluster

`worker-01` is **not listed in `profile_infra.yaml`** as a registered node with defined roles or services. Unlike the cluster's primary nodes — `agx-orin` (tier-2-deep-strategist, edge-ai-worker), `maynard-Z170N-Gaming-5` (tier-1-fast-tactician, bare-metal-inference), and `orin-nano` — `worker-01` has no persistent role assignment, no service definitions, and no drift tracking. It exists as an on-demand compute target that can be provisioned when needed but is not part of the always-on infrastructure.

### Service Bring-Up SOP (If Provisioned)

Per the homelab's **Service Bring-Up SOP** runbook, if `worker-01` were to be assigned a persistent service, the process would be:

1. **Select Node:** Confirm `worker-01` as the target (alongside `agx-orin`, `appliance`, etc.).
2. **Prepare Directory:** Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy Service:** Use Ansible playbooks from `~/homelab-iac/playbooks/<service>.yml` to deploy.
4. **Start Service:** Enable and start using OpenRC (Alpine's init system, not systemd).
5. **Verify & Rollback:** Run health checks, review logs, and rollback if issues arise.
6. **Post-Deployment Hygiene:** Commit changes to `homelab-iac` and update the wiki.

### Network Connectivity

| Interface | Detail |
|---|---|
| **IP Address** | `192.168.1.196` |
| **MAC Address** | `dc:a6:32:4e:56:be` |
| **Link Speed** | 1000 Mb/s (gigabit) |
| **Driver** | `bcmgenet` (Broadcom Gigabit Ethernet) |

The node connects to the homelab LAN at gigabit speed, which is sufficient for rapid RAM filesystem downloads during PXE boot and for network-attached workloads during operation.

---

## Key Design Decisions

- **Diskless by design:** Eliminating local storage removes a failure point and simplifies maintenance. There is no OS to patch, no disk to corrupt, and no state to manage.
- **RAM-only operation:** Every boot produces a clean slate. This is a security and reliability advantage — no residual data, no configuration drift.
- **No persistent role:** `worker-01` is intentionally kept out of `profile_infra.yaml`'s registered nodes. It is a utility node, not a permanent cluster member. This keeps the IaC inventory clean and avoids false drift alerts.
- **OpenRC over systemd:** Alpine's lightweight init system is appropriate for a minimal, ephemeral environment where systemd's full feature set would be unnecessary overhead.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **PXE** | Preboot Execution Environment | The network boot protocol that lets `worker-01` start without any local storage. The Pi 4's ROM bootloader uses PXE to fetch its OS over the network. |
| **DHCP** | Dynamic Host Configuration Protocol | The protocol PXE uses to obtain an IP address and locate the boot server. `worker-01` gets `192.168.1.196` via DHCP on each boot. |
| **IaC** | Infrastructure as Code | The practice of defining infrastructure (nodes, services, roles) in version-controlled files like `profile_infra.yaml`. `worker-01` is intentionally absent from IaC because it is ephemeral. |
| **RAM** | Random Access Memory | `worker-01`'s entire operating environment lives in RAM. This makes it fast but ephemeral — all state is lost on reboot. |
| **SOP** | Standard Operating Procedure | The documented runbook (`service-bringup-sop.md`) that defines how to deploy, verify, and roll back services on any node, including `worker-01` if provisioned. |
| **IaC drift** | Configuration Drift | The difference between defined intent (`defined`) and detected reality (`detected`) in `profile_infra.yaml`. Since `worker-01` is unregistered, it generates no drift alerts. |
| **OpenRC** | Open Run Command | Alpine Linux's init system. It manages services on `worker-01` instead of systemd, keeping the footprint minimal for a diskless node. |
| **aarch64** | ARM 64-bit Architecture | The CPU architecture of the Pi 4's Cortex-A72 processor. All software on `worker-01` must be compiled for aarch64. |
| **MAC** | Media Access Control |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:11 PM EST.*
