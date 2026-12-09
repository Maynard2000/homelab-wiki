# Pi 4 Worker Node (`pi4-worker-01`) — Deep Dive

## Overview

`pi4-worker-01` is a Raspberry Pi 4 Model B (Rev 1.1) operating as a **diskless worker node** in the homelab cluster. It is identified by hostname `pi4-worker-01`, reachable at **192.168.1.196**, and was last probed on **2026-12-06 at 08:51 UTC**. Its hardware profile is declared in `homelab-iac/hardware/pi4-worker-01.yaml` and feeds into the lab's topology visualization and telemetry pipeline.

---

## What Is Installed / Configured

`pi4-worker-01` runs a **diskless Alpine Linux RAM netboot** environment. There is no persistent OS on local storage. The node boots entirely from the network, loads its root filesystem into RAM, and operates as a transient compute resource.

| Layer | Status |
|---|---|
| **Hardware** | Raspberry Pi 4 Model B Rev 1.1 |
| **Network** | `eth0` up at 1000 Mb/s |
| **Storage** | No block devices — RAM only |
| **OS** | Alpine Linux (arm64), diskless |
| **Init** | OpenRC (Alpine default) |

---

## Hardware Inventory

| Component | Detail |
|---|---|
| **Model** | Raspberry Pi 4 Model B Rev 1.1 |
| **Node** | `pi4-worker-01` (`192.168.1.196`) |
| **CPU Cores** | 4 (ARM Cortex-A72, aarch64) |
| **CPU Clock** | Max 1500 MHz, running at **1100 MHz** |

- **GPU:** None detected (`gpu_lines: []`)
- **Memory:** Not reported — capacity and slot fields are empty in probe data
- **Block Devices:** None enumerated — confirms diskless operation
- **PCI Devices:** None (expected — Pi 4 has no PCI bus)
- **Network:** `eth0` — up, 1000 Mb/s, MAC `dc:a6:32:4e:56:be`, driver `bcmgenet`

### Notable Observations

- **CPU is throttled.** The current clock (1100 MHz) is well below the 1500 MHz maximum. This is typical for a Pi 4 under thermal or power constraints and limits sustained compute throughput.
- **Memory is unreported.** The probe returned empty fields for `max_capacity`, `total_slots`, and `slots`. This is a known limitation of the diskless Alpine probe and does not necessarily mean RAM is absent — the Pi 4 typically ships with 1–8 GB depending on variant.

---

## Services & Roles

Per the canonical Node YAML (`profile_infra.yaml`), `pi4-worker-01` has **no currently defined or detected services**:

| Category | Details |
|---|---|
| **Defined Role** | `diskless-alpine-worker` |
| **Detected Role** | `diskless-alpine-worker` |
| **Future Role** | `seaweedfs-volume` |
| **Defined Services** | None |
| **Detected Services** | None |
| **Loaded Models** | None |

The node's role is purely as a **transient compute worker** — it is available for on-demand task execution via Ansible but does not host any persistent services today.

### Future Plans: SeaweedFS Volume

The `future` role of `seaweedfs-volume` indicates a planned deployment of a [SeaweedFS](https://github.com/seaweedfs/seaweedfs) distributed storage volume on this node. This would give the homelab a lightweight, S3-compatible object store backed by the Pi's network-attached RAM. No playbook or port assignment exists yet in the canonical files.

---

## How It Is Deployed & Wired Together

### Network Boot & Identity

The node PXE-boots Alpine Linux into RAM over `eth0`. Its identity (`pi4-worker-01`) and IP (`192.168.1.196`) are assigned via the homelab's DHCP/DNS infrastructure. SSH access is configured through the standard inventory endpoint variables (`${INVENTORY.pi4-worker-01.ssh_port}`, `${INVENTORY.pi4-worker-01.fqdn}`).

### Ansible & IaC Integration

- **Inventory:** The node is registered in `~/homelab-iac/inventory.json` and referenced in `profile_infra.yaml` under the `pi4-worker-01` key.
- **Hardware Declaration:** `homelab-iac/hardware/pi4-worker-01.yaml` captures the probed hardware state (CPU, NIC, block devices) and is consumed by the topology/telemetry pipeline.
- **Service Bringup:** Per the Service Bringup SOP (`wiki.home/runbooks/service-bringup-sop.md`), any future service on this node would follow the standard flow: select node → prepare `/opt/<service>` directory → deploy via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`) → start via OpenRC → verify health and logs.

### Drift Status

The node reports **zero drift** — its defined state (active, diskless-alpine-worker) matches its detected state exactly. No models are loaded, no services are running, and no discrepancies exist between intent and reality.

### Data Flow Summary

1. **Boot:** PXE → Alpine RAM disk → network identity assigned
2. **Discovery:** Hardware probe writes `pi4-worker-01.yaml` → ingested by telemetry
3. **Orchestration:** Ansible targets the node via SSH for ad-hoc or playbook-driven tasks
4. **No persistent data path** — all state is ephemeral and lost on reboot

---

## Cluster Context

`pi4-worker-01` sits alongside heavier nodes in the cluster:

| Node | IP | Role |
|---|---|---|
| `agx-orin` | *(see inventory)* | Tier-2 deep strategist / edge AI |
| `maynard-Z170N-Gaming-5` | *(see inventory)* | Tier-1 fast tactician / inference |
| `pi4-worker-01` | `192.168.1.196` | Diskless Alpine worker |

The Pi 4 is best suited for lightweight, short-lived tasks — CI runners, network utilities, or future SeaweedFS volume hosting — rather than GPU-accelerated inference workloads handled by the AGX Orin or the GTX 1080 Ti-equipped desktop.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:10 PM EST.*
