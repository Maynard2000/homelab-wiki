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
- **Memory is unreported.** The probe data shows empty `max_capacity` and zero `total_slots`, meaning the RAM netboot image either does not expose memory info via the expected sysfs paths or the probe did not capture it.

---

## Services & Roles

### Current State

Per `profile_infra.yaml`, `pi4-worker-01` has **no active services** defined, detected, or running:

- **Defined services:** `[]` (none)
- **Detected services:** `[]` (none)
- **Loaded models:** `[]` (none)

This is expected. The node is a **bare worker** — it provides raw compute capacity but does not host any inference or application services today.

### Defined Role

| Role | Status |
|---|---|
| `diskless-alpine-worker` | Defined & detected |

The node's sole declared role is `diskless-alpine-worker`. It is available for task assignment via the orchestrator but carries no persistent workloads.

### Future Role

- **`seaweedfs-volume`** — Planned but not yet deployed. This would turn the Pi into a distributed storage volume node using SeaweedFS. No port, unit, or service definition exists yet.

---

## How It Is Deployed & Wired Together

### Network Boot & Identity

The node PXE-boots (or netboots via TFTP) into an Alpine Linux RAM disk. Its identity is established through:

1. **Hardware YAML** (`homelab-iac/hardware/pi4-worker-01.yaml`) — declares the physical hardware profile discovered by probing.
2. **Node YAML** (`profile_infra.yaml` → `pi4-worker-01` block) — registers the node in the cluster inventory with endpoint resolution via `${INVENTORY.pi4-worker-01.*}` variables.

### Deployment Path (Per Service Bringup SOP)

If a service were to be deployed on this node, the standard procedure from `service-bringup-sop.md` applies:

1. **Select node** — `pi4-worker-01` is listed in the inventory as a valid target.
2. **Prepare directory** — Create `/opt/<service>` on the node.
3. **Deploy via Ansible** — Use `~/homelab-iac/playbooks/<service>.yml`.
4. **Start service** — Enable via **OpenRC** (Alpine's init system, not systemd).
5. **Verify** — Health check, log review, rollback if needed.

### Data Flow

```
Discovery Probe → pi4-worker-01.yaml (hardware state)
                      ↓
              profile_infra.yaml (role/service registration)
                      ↓
              Orchestrator (task assignment, no persistent services)
```

The node is **passive** — it does not push telemetry or serve models. It waits for the orchestrator to assign work. With no services running and no loaded models, its current contribution is **availability as ephemeral compute**.

### Drift Status

| Field | Value |
|---|---|
| **Defined status** | `active` |
| **Detected status** | `active` |
| **Drift** | `none` |

No drift exists between declared intent and observed reality. The node is online, reachable, and matches its registered state.

---

## Summary

`pi4-worker-01` is a minimal-footprint, diskless Raspberry Pi 4 serving as an on-demand worker in the homelab. It has no services, no models, and no persistent storage. Its value is **flexibility** — it can be provisioned for short-lived tasks via Ansible and OpenRC, with a future plan to become a SeaweedFS storage volume node. Today, it sits idle but ready.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:58 AM EST.*
