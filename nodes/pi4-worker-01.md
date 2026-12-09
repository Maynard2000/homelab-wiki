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
- **No GPU.** All workloads must run on CPU inference or be offloaded to other cluster nodes with accelerators.

---

## Roles & Services

### Current Role

The node's defined and detected role is **`diskless-alpine-worker`**. Both intent (defined) and observed reality (detected) agree — no drift.

### Active Services

**None.** The `services` block in the node YAML is empty across all three states:

- **Defined:** `[]`
- **Detected:** `[]`
- **Future:** `[]`

This node currently runs no persistent services. It is available for on-demand or ephemeral workloads dispatched by the orchestrator.

### Planned Role (Future)

The node YAML declares a **future role** of **`seaweedfs-volume`**, indicating a planned deployment as a distributed storage volume node using SeaweedFS. This has not yet been provisioned.

---

## Deployment & Wiring

### How It's Managed

Per the **Service Bringup SOP** (`wiki.home/runbooks/service-bringup-sop.md`), `pi4-worker-01` is listed as a valid target node in the cluster inventory. When a service is assigned to it, the standard procedure applies:

1. **Node Selection** — chosen from the inventory list (includes `pi4-worker-01`)
2. **Directory Prep** — create `/opt/<service>` on the node
3. **Deploy** — use Ansible playbooks from `~/homelab-iac/playbooks/<service>.yml`
4. **Start** — enable via **OpenRC** (Alpine's init system, not systemd)
5. **Verify** — health check, log review, rollback if needed

### Infrastructure Profile

The node is registered in `profile_infra.yaml` with:

- **Endpoint:** IP resolved from `${INVENTORY.pi4-worker-01.ip}` (192.168.1.196), SSH port and FQDN from inventory
- **Status:** `active` across defined, detected, and future states
- **Drift:** `none` — no divergence between declared intent and observed state
- **Loaded Models:** `[]` — no inference models running

### Data Flow

As a diskless node, `pi4-worker-01` has no persistent data path. Any state is lost on reboot. When services are deployed (current or future), they would follow the standard Ansible-driven provisioning flow from the `homelab-iac` repository. The node communicates over its `eth0` interface at gigabit speed.

---

## Cluster Context

`pi4-worker-01` sits alongside other cluster nodes with varying capabilities:

| Node | Role | Accelerator |
|---|---|---|
| `agx-orin` | tier-2-deep-strategist | Jetson AGX Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `pi4-worker-01` | diskless-alpine-worker | None |

The Pi 4 serves as a lightweight, ephemeral compute resource — useful for stateless tasks, network utilities, or as a future SeaweedFS storage volume once provisioned.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:04 PM EST.*
