# Node Deep-Dive: `pi4-worker-01` (`192.168.1.196`)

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
- **Memory is unreported.** The probe returned empty fields for `max_capacity`, `total_slots`, and `slots`. This is a known gap in the diskless Alpine probe path — the node's RAM size is not captured in `pi4-worker-01.yaml`.

---

## Roles & Services

Per the node YAML in `profile_infra.yaml`, `pi4-worker-01` carries the following role assignments:

| Category | Roles |
|---|---|
| **Defined** | `diskless-alpine-worker` |
| **Detected** | `diskless-alpine-worker` |
| **Future** | `seaweedfs-volume` |

- **Currently defined services:** **None.** Both `services.defined` and `services.detected` are empty arrays. No ports, systemd/OpenRC units, or model endpoints are registered.
- **Future plans:** A `seaweedfs-volume` role is earmarked, indicating the node may eventually serve as a distributed storage volume node using SeaweedFS.
- **Loaded models:** None (`loaded_models: []`). This node does not run any LLM inference workloads.

---

## Deployment & Wiring

### How the Node Is Managed

1. **Hardware declaration:** The file `homelab-iac/hardware/pi4-worker-01.yaml` captures probe data (CPU, NIC, block devices) and is the source of truth for hardware specs.
2. **Profile registration:** The node YAML block in `profile_infra.yaml` registers the node with `registered: true`, assigns its role, and tracks defined vs. detected state.
3. **Endpoint resolution:** The node's address, SSH port, and FQDN are resolved via `${INVENTORY.pi4-worker-01.*}` template variables from `~/homelab-iac/inventory.json`.
4. **Service bringup (when needed):** Per the Service Bringup SOP (`wiki.home/runbooks/service-bringup-sop.md`), deploying a service to this node would follow the standard flow:
   - Select node based on resource requirements
   - Create service directory (e.g., `/opt/<service>`)
   - Deploy via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`)
   - Start and enable using **OpenRC** (not systemd — Alpine default)
   - Verify with health checks and log review

### Data Flow

Since no services are currently running, there are no active data flows. The node's contribution to the cluster is primarily as a **registered, probe-monitored resource** — its hardware YAML feeds the topology map and drift detection pipeline. The `status.drift` field is `none`, meaning defined and detected states are in sync.

### Historical Note

A prior session recorded that `pi4-worker-01` encountered errors while checking Docker status. This aligns with the diskless Alpine environment — Docker may not be installed or may fail to initialize without persistent storage for its overlay filesystem.

---

## Cluster Context

`pi4-worker-01` sits alongside these active inference nodes:

| Node | IP | Role |
|---|---|---|
| `agx-orin` | *(see inventory)* | Tier-2 deep strategist |
| `maynard-Z170N-Gaming-5` | *(see inventory)* | Tier-1 fast tactician |

Both run `llama-server` on port **8080** with loaded models. `pi4-worker-01` does not participate in LLM inference today.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:50 PM EST.*
