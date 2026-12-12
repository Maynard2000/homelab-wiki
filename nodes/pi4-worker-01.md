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

1. **PXE Boot:** On power-on, the Pi 4's ROM-based PXE bootloader broadcasts a DHCP request on `eth0`. A DHCP server (likely Pi-hole or a dedicated DHCP service on the cluster) assigns IP **192.168.1.196** and points the node to a PXE boot server.
2. **TFTP / Boot Image:** The node downloads a lightweight Alpine Linux aarch64 netboot image via TFTP. This image contains a minimal kernel and initramfs — just enough to mount a root filesystem over the network.
3. **RAM Root:** The initramfs loads the entire root filesystem into a RAM disk (tmpfs). No writes go to local storage. The node is fully ephemeral — a reboot wipes all state.
4. **OpenRC Init:** Alpine uses OpenRC as its init system (not systemd). Services, if any, are managed via OpenRC runlevels and `/etc/init.d/` scripts.

### Role in the Cluster

`worker-01` is a **provisioned-on-demand compute target**. It does not run any persistent roles defined in `profile_infra.yaml`. Unlike the always-on nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`), `worker-01` has no registered services, no defined roles, and no drift tracking. It exists as a flexible resource that can be booted when extra compute is needed and powered down when idle.

### Network Wiring

- **IP Address:** `192.168.1.196`
- **Interface:** `eth0` at 1000 Mb/s (gigabit Ethernet via the Pi 4's onboard NIC)
- **MAC Address:** `dc:a6:32:4e:56:be`
- **Driver:** `bcmgenet` (Broadcom Gigabit Ethernet)

The node sits on the same LAN as the rest of the cluster. When provisioned, it would communicate with other nodes over standard SSH and HTTP/HTTPS ports.

### Deployment Method

Per the homelab's **Service Bringup SOP**, any service deployed to `worker-01` would follow this workflow:

1. Select the node (`worker-01`) as the target.
2. Create a service directory (e.g., `/opt/<service>`).
3. Deploy via Ansible playbooks from `~/homelab-iac/playbooks/`.
4. Start and enable the service using OpenRC.
5. Verify health, review logs, and commit changes to the `homelab-iac` repo.

Since no services are currently defined, this node is in a **clean, unprovisioned state** — ready for workloads but not actively running any.

---

## Key Differences from Other Cluster Nodes

| Node | Role | Persistence |
|---|---|---|
| `agx-orin` | AI inference (Qdrant, RAG, LLM) | Always-on, systemd |
| `maynard-Z170N-Gaming-5` | Fast tactical inference (llama-server) | Always-on, systemd |
| `worker-01` | On-demand compute | Diskless, ephemeral |

`worker-01` trades persistence for flexibility. It boots in seconds, runs from RAM, and leaves no trace on shutdown. This makes it ideal for burst workloads, testing, or CI/CD tasks that don't require persistent state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **PXE** | Preboot Execution Environment | The protocol `worker-01` uses to boot from the network with no local OS. Without PXE, a diskless Pi 4 cannot start. |
| **TFTP** | Trivial File Transfer Protocol | The lightweight protocol used during PXE to download the boot image. Faster and simpler than HTTP for small files. |
| **DHCP** | Dynamic Host Configuration Protocol | Assigns the IP address (192.168.1.196) and provides PXE boot server info during the initial network handshake. |
| **RAM disk / tmpfs** | Random Access Memory filesystem | The entire root filesystem lives in RAM. This is why the node is ephemeral — all data vanishes on reboot. |
| **OpenRC** | Open Run Control | Alpine Linux's init system. Manages service startup/shutdown via runlevels. Different from systemd used on other cluster nodes. |
| **aarch64** | ARM 64-bit architecture | The CPU architecture of the Pi 4. All software (kernel, packages) must be compiled for aarch64, not x86_64. |
| **NIC** | Network Interface Card | The `eth0` interface on the Pi 4, capable of 1000 Mb/s gigabit speeds. |
| **IaC** | Infrastructure as Code | The homelab uses Ansible playbooks and `profile_infra.yaml` to define node states. `worker-01`'s clean state is tracked here. |
| **CI/CD** | Continuous Integration / Continuous Deployment | A likely use case for `worker-01` — ephemeral nodes are perfect for running disposable build/test pipelines. |
| **SOP** | Standard Operating Procedure | The documented runbook (`service-bringup-sop.md`) that governs how services are deployed to any node, including `worker-01`. |
| **Drift** | Configuration drift | The difference between defined intent (`profile_infra.yaml`) and detected reality. `worker-01` has no drift because

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:55 AM EST.*
