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
- **No persistent storage.** With zero block devices enumerated, all state is ephemeral. Any data written is lost on reboot.

---

## Role & Services

Per the node YAML in `profile_infra.yaml`, `pi4-worker-01` carries the following role assignments:

| Category | Role |
|---|---|
| **Defined** | `diskless-alpine-worker` |
| **Detected** | `diskless-alpine-worker` |
| **Future** | `seaweedfs-volume` |

- **Defined vs. Detected:** Both match — no drift. The node is operating exactly as intended.
- **Future role (`seaweedfs-volume`):** A planned role to run a SeaweedFS volume server, likely providing distributed object storage to the cluster. This has **not yet been deployed**.

### Active Services

**None.** The node YAML confirms:

- `services.defined: []`
- `services.detected: []`
- `services.future: []`
- `loaded_models: []`

No systemd/OpenRC units, no listening ports, and no model serving are configured on this node currently. It is a bare worker node available for task assignment.

---

## How It Is Deployed & Wired Together

### Inventory Registration

The node is registered in `homelab-iac/inventory.json` and referenced in `profile_infra.yaml` under the `pi4-worker-01` key. Its endpoint details (IP, SSH port, FQDN) are resolved via `${INVENTORY.pi4-worker-01.*}` variable interpolation from the inventory source.

### Hardware Declaration

The file `homelab-iac/hardware/pi4-worker-01.yaml` captures the probed hardware state. This is a **detected** (machine-observed) artifact, refreshed by the discovery pipeline. It feeds:

- Topology visualization
- Drift detection (comparing defined intent vs. detected reality)
- Resource budgeting for service placement decisions

### Service Bringup Path

Per the **Service Bringup SOP** (`wiki.home/runbooks/service-bringup-sop.md`), `pi4-worker-01` is listed as a valid target node. The deployment flow would be:

1. **Select node** — chosen from inventory based on resource fit
2. **Prepare directory** — create `/opt/<service>` on the node
3. **Deploy via Ansible** — run playbook from `~/homelab-iac/playbooks/<service>.yml`
4. **Start service** — enable via OpenRC (Alpine's init system)
5. **Verify** — health check, log review, rollback if needed

### Cluster Context

`pi4-worker-01` sits alongside these AI/inference nodes in the cluster:

| Node | IP | Role |
|---|---|---|
| `agx-orin` | *(from inventory)* | Tier-2 deep strategist, LLM on `:8080` |
| `maynard-Z170N-Gaming-5` | *(from inventory)* | Tier-1 fast tactician, LLM on `:8080` |
| `pi4-worker-01` | `192.168.1.196` | Diskless worker, no services yet |

The Pi 4 is the lightest-weight node in the cluster — no GPU, no persistent storage, throttled CPU. It is best suited for lightweight, stateless workloads or as a future SeaweedFS volume server once the planned role is activated.

---

## Drift Status

| Field | Value |
|---|---|
| **Status** | `active` (defined, detected, future all match) |
| **Drift** | `none` |

No configuration drift detected. The node is operating in its intended state.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:40 AM EST.*
