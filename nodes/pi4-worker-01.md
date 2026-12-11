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

- **CPU is throttled.** The current clock (1100 MHz) is well below the 1500 MHz maximum. This is typical of Raspberry Pi thermal throttling or deliberate power-saving configuration. For a diskless worker that boots on demand, this is acceptable — the node is not intended for sustained heavy compute.
- **No persistent state.** Because the root filesystem lives entirely in RAM, any changes made during a session are lost on reboot. This is by design: `worker-01` is a clean-slate compute target, not a long-running service host.
- **No registered services in `profile_infra.yaml`.** Unlike `agx-orin` (which runs Qdrant, raphael-rag, and llama-server) or `maynard-Z170N-Gaming-5` (which runs llama-server), `worker-01` has no defined or detected services listed in the infrastructure profile. It is provisioned ad-hoc.

---

## How It Fits Into the Homelab

### Boot & Network Flow

1. **PXE Boot:** On power-on, the Pi 4's ROM bootloader (or a USB-to-Ethernet adapter with PXE support) broadcasts a DHCP request. PiHole (`pihole-FTL`, port 53) handles DNS, and the DHCP infrastructure directs the node to a PXE boot server.
2. **RAM Disk Load:** The node downloads a minimal Alpine Linux aarch64 kernel and initramfs over the network. The root filesystem is loaded into RAM (tmpfs).
3. **OpenRC Init:** Alpine's OpenRC init system starts essential services (networking, SSH) from the RAM disk. No systemd is present.
4. **On-Demand Work:** The node accepts SSH connections and executes workloads as directed. When the session ends or the node reboots, all state is wiped.

### Role in the Cluster

`worker-01` serves as a **transient compute target** — useful for:

- Testing Ansible playbooks without risking persistent nodes
- Running short-lived batch jobs or CI tasks
- Experimenting with network configurations in an isolated, disposable environment

It is **not** a permanent service host. For persistent workloads, the homelab relies on `agx-orin` (AI inference, RAG, vector DB) and `maynard-Z170N-Gaming-5` (fast tactical inference with a GTX 1080 Ti).

### Deployment & Management

- **Ansible:** Service deployments across the homelab use Ansible playbooks stored in `~/homelab-iac/playbooks/`. The standard bring-up procedure (per the service bring-up SOP) is: prepare a directory on the target node, deploy via playbook, start the service, and verify health.
- **Infrastructure Profile:** `worker-01` is not listed as a registered node in `profile_infra.yaml`, meaning it is not tracked for drift detection or role assignment. It exists as a raw hardware asset, not a managed service node.
- **No systemd units:** Since the node runs OpenRC and has no persistent services, there are no systemd unit files or service definitions to manage.

---

## Comparison with Other Cluster Nodes

| Node | Role | Key Services |
|---|---|---|
| `agx-orin` | AI inference, RAG, vector DB | Qdrant (`:6333`), raphael-rag (`:8002`), llama-server (`:8080`) |
| `maynard-Z170N-Gaming-5` | Fast tactical inference | llama-server (`:8080`) |
| `worker-01` | Transient compute | None (diskless, on-demand) |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **PXE** | Preboot Execution Environment | The protocol `worker-01` uses to boot from the network with no local storage. PXE lets the Pi 4 fetch its OS over Ethernet. |
| **RAM** | Random-Access Memory | `worker-01`'s entire root filesystem lives in RAM. This makes it fast but ephemeral — all state is lost on reboot. |
| **DHCP** | Dynamic Host Configuration Protocol | Assigns IP addresses and boot parameters to `worker-01` at startup, directing it to the PXE server. |
| **DNS** | Domain Name System | Resolves hostnames across the cluster. PiHole (`pihole-FTL`, port 53) handles DNS for the homelab. |
| **SSH** | Secure Shell | The protocol used to remotely access `worker-01` once it has booted. |
| **IaC** | Infrastructure as Code | The homelab's approach of defining infrastructure (nodes, services, roles) in version-controlled files like `profile_infra.yaml` and Ansible playbooks. |
| **SOP** | Standard Operating Procedure | Documented step-by-step processes (e.g., the service bring-up SOP) that ensure consistent, repeatable deployments. |
| **tmpfs** | Temporary File System | A RAM-backed filesystem. Alpine's diskless root uses tmpfs, meaning writes go to memory, not disk. |
| **OpenRC** | Open Run Control | Alpine Linux's init system, used instead of systemd. Manages service startup on `worker-01`. |
| **systemd** | System Daemon | The init system used by most Linux distributions (and some homelab nodes like `agx-orin`). Not present on `worker-01`. |
| **aarch64** | ARM 64-bit Architecture | The CPU architecture of the Pi 4 and `

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:23 AM EST.*
