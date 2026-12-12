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

1. **PXE Boot:** On power-on, the Pi 4's ROM-based PXE bootloader broadcasts a DHCP request on `eth0`. A DHCP server (likely Pi-hole or a dedicated DHCP service in the cluster) assigns IP **192.168.1.196** and points the node to a TFTP/HTTP boot server.
2. **Netboot Payload:** The Pi 4 downloads a bootable kernel and initramfs over the network. Because the Pi 4 lacks native PXE support in its ROM, a custom bootloader (such as `radxa`-style u-boot or a chainloaded bootloader on SD/EEPROM) initiates the PXE handshake.
3. **RAM Root:** The initramfs mounts a compressed root filesystem (Alpine Linux aarch64) into a `tmpfs` (RAM disk). No writes go to local storage — the entire OS lives in volatile memory.
4. **OpenRC Init:** Alpine's default init system, OpenRC, starts essential services (networking, SSH daemon) so the node is reachable for orchestration.

### Role in the Cluster

`worker-01` is **not registered** in `profile_infra.yaml` as a persistent node with defined roles or services. Unlike `agx-orin` (tier-2-deep-strategist, edge-ai-worker) or `maynard-Z170N-Gaming-5` (tier-1-fast-tactician, bare-metal-inference), `worker-01` has no:

- Defined roles (no `defined`, `detected`, or `future` role assignments)
- Registered services (no ports, units, or state entries)
- Drift tracking (no `status` block)

This means `worker-01` is provisioned **on demand** — likely by an orchestration layer or Ansible playbook — and decommissioned when work is complete. Its diskless design makes it ideal for ephemeral, disposable compute tasks where state persistence is unnecessary or undesirable.

### Deployment via Ansible

Per the homelab's **Service Bringup SOP** (runbook), any service deployment to a node follows this pattern:

1. **Select the node** (e.g., `worker-01`) from the inventory.
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible playbook** (e.g., `~/homelab-iac/playbooks/<service>.yml`).
4. **Start and enable** the service using OpenRC (since this is Alpine, not systemd).
5. **Verify** via health check and log review.

Since `worker-01` has no persistent services, any Ansible playbooks targeting it would be ephemeral — deploying workloads that are torn down after execution.

### Network Integration

- **Subnet:** 192.168.1.0/24 (same as all cluster nodes)
- **DNS:** Resolved via the cluster's Pi-hole instance (port 53, running on the Pi-hole node)
- **SSH:** Standard SSH access for remote management during active sessions
- **No inbound service ports:** Since no daemons run persistently, no ports are permanently open

---

## Data Flow Summary

```
Power On → PXE/DHCP → TFTP Boot → RAM Root (Alpine) → OpenRC → SSH Ready
                                                              ↓
                                              Ansible Playbook (ephemeral workload)
                                                              ↓
                                              Task Complete → Power Off / Reboot
                                                              ↓
                                              RAM Wiped → Clean Slate
```

Every reboot returns `worker-01` to a pristine state. This makes it a zero-maintenance, zero-drift node by design.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **PXE** | Preboot Execution Environment | The protocol `worker-01` uses to boot from the network with no local OS. Without PXE, a diskless node cannot start. |
| **DHCP** | Dynamic Host Configuration Protocol | Assigns the IP address (192.168.1.196) and boot server info during PXE handshake. |
| **TFTP** | Trivial File Transfer Protocol | Lightweight protocol used to transfer the initial boot files (kernel, initramfs) over the network. |
| **RAM Disk / tmpfs** | Random-Access Memory File System | The in-memory filesystem that holds the entire OS. Volatile — everything is lost on reboot, ensuring a clean state every boot. |
| **OpenRC** | Open Run-C Service | Alpine Linux's init system (replaces systemd). Manages service startup on this node. |
| **IaC** | Infrastructure as Code | The homelab's approach of defining all node configs in `profile_infra.yaml` and deploying via Ansible playbooks. `worker-01`'s absence from persistent IaC definitions is itself a deliberate architectural choice. |
| **Ansible** | (proper name) | The automation tool used to deploy and configure services across all homelab nodes, including ephemeral targets like `worker-01`. |
| **SOP** | Standard Operating Procedure | The documented runbook (`service-bringup-sop.md`) that governs how services are deployed, verified, and rolled back across nodes. |
| **Drift** | Configuration Drift | The difference between defined intent (`profile_infra.yaml`) and detected reality. `worker-01` has no drift tracking because it's intentionally stateless. |
| **aarch64** | ARM 64-bit Architecture | The CPU instruction set of the Pi 4's Cortex-A

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:19 PM EST.*
