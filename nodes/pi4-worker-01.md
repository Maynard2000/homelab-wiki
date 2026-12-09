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

## Role & Services

Per the Node YAML in `profile_infra.yaml`, `pi4-worker-01` has a clearly defined role:

| Category | Value |
|---|---|
| **Defined Role** | `diskless-alpine-worker` |
| **Detected Role** | `diskless-alpine-worker` |
| **Future Role** | `seaweedfs-volume` |
| **Drift** | None |

- **Currently running services:** **None.** Both `services.defined` and `services.detected` are empty arrays. This node is not hosting any application services today.
- **Loaded models:** None (`loaded_models: []`).
- **Docker:** Previously encountered errors during Docker status checks (per past thread logs), consistent with a diskless Alpine node where Docker may not be installed or may fail to initialize without persistent storage.

### Future Plans: SeaweedFS Volume

The `future` role of `seaweedfs-volume` indicates a planned deployment of a **SeaweedFS** distributed storage volume on this node. This would turn the Pi 4 into a lightweight S3-compatible or filer storage endpoint in the cluster. No playbook, port, or unit is defined yet for this service.

---

## How It Is Deployed & Wired Together

### Infrastructure-as-Code Declaration

The node is registered in `profile_infra.yaml` under the `pi4-worker-01` key with:

- **Endpoint:** IP resolved from `${INVENTORY.pi4-worker-01.ip}` (192.168.1.196), SSH port and FQDN from inventory variables.
- **Hardware specs:** All fields reference `${INVENTORY.pi4-worker-01.*}` variables, pulling from the central `homelab-iac/inventory.json` (snapshot: 2026-12-03).
- **Status tracking:** Defined, detected, and future statuses are all `active` with **zero drift** — the node's observed state matches operator intent.

### Service Bringup Path (When Needed)

Per the **Service Bringup SOP** (`wiki.home/runbooks/service-bringup-sop.md`), deploying a service to this node would follow:

1. **Pre-flight:** Verify memory budget, port availability, and secrets handling.
2. **Prepare directory:** Create `/opt/<service>` on the node.
3. **Deploy via Ansible:** Run the relevant playbook from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start service:** Enable via **OpenRC** (Alpine's init system, not systemd).
5. **Verify:** Health check, log review, and rollback if needed.

### Network Identity

| Attribute | Value |
|---|---|
| **IP** | `192.168.1.196` |
| **MAC** | `dc:a6:32:4e:56:be` |
| **Interface** | `eth0` (1000 Mb/s, `bcmgenet` driver) |

The node is reachable over SSH on the standard port (resolved from inventory). No additional service ports are open since no services are running.

---

## Summary

`pi4-worker-01` is a lean, diskless Raspberry Pi 4 that boots Alpine Linux into RAM and currently runs **no services**. It is fully registered in the IaC inventory with zero drift. Its CPU is throttled to 1100 MHz (below the 1500 MHz max), and memory details are unreported. The node's planned future role as a **SeaweedFS volume** has not yet been provisioned. Any service deployment would follow the standard Ansible + OpenRC bringup SOP.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:52 AM EST.*
