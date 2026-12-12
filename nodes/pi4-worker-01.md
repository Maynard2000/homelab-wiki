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
2. **RAM Load:** The boot image (Alpine Linux netboot) is downloaded over the network and loaded entirely into RAM. No data is written to local storage.
3. **Init:** OpenRC starts as PID 1. Because the node is diskless and stateless, no persistent service units are enabled. The node comes up as a minimal shell environment.
4. **Ephemeral Lifecycle:** When the node is no longer needed, it can be powered off or rebooted. All state is lost — this is by design.

### Role in the Cluster

`worker-01` is **not** listed as a registered node in `profile_infra.yaml`. The canonical infrastructure profile registers the following active nodes:

| Node | IP (via inventory) | Role |
|---|---|---|
| `agx-orin` | `${INVENTORY.agx-orin.ip}` | tier-2-deep-strategist, edge-ai-worker |
| `maynard-Z170N-Gaming-5` | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` | tier-1-fast-tactician, bare-metal-inference |
| `orin-nano` | `${INVENTORY.orin-nano.ip}` | (registered in profile) |
| `sandbox` | `${INVENTORY.sandbox.ip}` | staging-worker, ci-sandbox |

This means `worker-01` is either:
- **Unregistered / decommissioned** from the active IaC profile, or
- **On-demand only** — provisioned ad-hoc for burst compute or testing, not tracked in the persistent inventory.

### Service Bringup SOP (If Provisioned)

Per the homelab runbook (`service-bringup-sop.md`), if `worker-01` were to be brought into service, the standard procedure is:

1. **Select the node** from the inventory (e.g., `worker-01`).
2. **Prepare directory:** Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible:** Use playbooks from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start & enable:** Use OpenRC (Alpine's init system) to start the service.
5. **Verify:** Run health checks, review logs, and rollback if needed.
6. **Post-deploy hygiene:** Commit changes to `homelab-iac`, update the wiki.

### Data Flow Context

Since `worker-01` is diskless and unregistered, it does **not** participate in the cluster's primary data flows:

- **LLM inference** runs on `agx-orin` (port 8080, Qwen4-35B model) and `maynard-Z170N-Gaming-5` (port 8080, qwen2.5-coder-7b).
- **Vector search (Qdrant)** runs on `agx-orin` (port 6333).
- **RAG service** runs on `agx-orin` (port 8002).
- **DNS / ad-blocking (Pi-hole)** runs on the `pihole` node (port 53).
- **Reverse proxy (Caddy)** runs on the `pihole` node (port 80).

`worker-01` has no assigned ports, no running services, and no systemd or OpenRC units configured.

---

## Key Takeaways

- `worker-01` is a **stateless PXE-booted Pi 4** — useful for ephemeral compute but not part of the persistent cluster.
- It is **not registered** in `profile_infra.yaml`, meaning no drift detection, no service monitoring, and no role assignment applies.
- If you need persistent compute, the registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `sandbox`) are the correct targets.
- If you want to re-register `worker-01`, add it to `profile_infra.yaml` with its endpoint, hardware specs, roles, and services, then deploy via Ansible playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **PXE** | Preboot Execution Environment | The protocol `worker-01` uses to boot from the network with no local OS. PXE lets the Pi 4 load Alpine Linux into RAM over `eth0`. |
| **RAM** | Random-Access Memory | `worker-01` runs entirely in RAM. All state is lost on reboot — this is intentional for diskless operation. |
| **IaC** | Infrastructure as Code | The homelab uses `profile_infra.yaml` and Ansible playbooks to declare and manage node state. `worker-01` is absent from IaC, so it is unmanaged. |
| **DNS** | Domain Name System | Pi-hole on the `pihole` node handles DNS (port 53). `worker-01` would use this for name resolution during PXE boot. |
| **RAG** | Retrieval-Augmented Generation | The cluster's AI pipeline uses Qdrant (vector DB) and `raphael-rag` (port 8002) on `agx-orin`. `worker-01` does not participate in RAG. |
| **LLM** | Large Language

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:26 PM EST.*
