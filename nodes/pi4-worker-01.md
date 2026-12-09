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
- **Memory is unreported.** The probe data shows empty `max_capacity` and zero `total_slots`, meaning the RAM netboot image either does not expose memory info via the standard sysfs paths or the probe did not capture it.

---

## Services & Roles

### Current State

Per the Node YAML in `profile_infra.yaml`, `pi4-worker-01` has **no services defined, detected, or running**:

- **Defined role:** `diskless-alpine-worker`
- **Detected role:** `diskless-alpine-worker` (matches intent — no drift)
- **Services:** `[]` (empty — no services deployed)
- **Loaded models:** `[]` (no inference workloads)
- **Drift:** `none`

This node is a bare worker shell. It is registered, reachable, and active, but carries no workloads today.

### Planned / Future Role

The Node YAML declares one **future** role:

- **`seaweedfs-volume`** — a planned SeaweedFS distributed storage volume node. This would give the cluster a lightweight, S3-compatible object store target. No service definition, port, or unit file exists yet for this role.

---

## How It Is Deployed & Wired Together

### Network Boot Flow

As a diskless Alpine node, the boot sequence is:

1. **PXE/TFTP boot** — The Pi 4's bootloader loads a network boot image over `eth0`.
2. **RAM filesystem** — The Alpine root filesystem is loaded entirely into RAM. No persistent writes occur.
3. **OpenRC init** — Alpine's default init system starts services. Since no services are configured, the node sits idle.
4. **SSH access** — The node is reachable via SSH at `192.168.1.196` on the standard port (referenced as `${INVENTORY.pi4-worker-01.ssh_port}` in the IaC inventory).

### IaC Integration

The node is registered in `profile_infra.yaml` with:

- **Inventory source:** `~/homelab-iac/inventory.json`
- **IaC repo:** `~/homelab-iac`
- **Endpoint:** Address, SSH port, and FQDN are resolved from inventory variables

Any service deployment to this node would follow the **Service Bringup SOP** (`wiki.home/runbooks/service-bringup-sop.md`):

1. Select node based on resource requirements
2. Create service directory (e.g., `/opt/<service>`)
3. Deploy via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`)
4. Start and enable using OpenRC (Alpine's init system, not systemd)
5. Verify health and logs

### Cluster Position

`pi4-worker-01` is one of eight nodes in the homelab inventory. Unlike GPU-equipped nodes (`agx-orin`, `maynard-Z170N-Gaming-5`) that run `llama-server` on port 8080, this Pi 4 has no accelerator and no inference workload. Its value is as a **lightweight, ephemeral compute resource** — useful for stateless tasks, CI runners, or (per the future plan) as a SeaweedFS storage volume target.

---

## Summary

| Aspect | Status |
|---|---|
| **Node** | `pi4-worker-01` (`192.168.1.196`) |
| **Role** | Diskless Alpine worker |
| **Services** | None deployed |
| **Future** | SeaweedFS volume node |
| **Drift** | None |

The node is healthy, registered, and ready for work — but currently idle.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:45 AM EST.*
