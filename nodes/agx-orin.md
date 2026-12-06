# Node Deep-Dive: agx-orin

## Overview

The **NVIDIA Jetson AGX Orin Developer Kit** (`agx-orin`) is a tier-2 edge AI node in the homelab, serving as a deep-strategist and edge-ai-worker. It runs a large language model inference server (llama.cpp) on ARM64 hardware with CUDA-accelerated GPU inference, and is fully managed via Ansible playbooks from the control plane.

---

## Hardware Specifications

| Component | Detail |
|-----------|--------|
| **Model** | NVIDIA Jetson AGX Orin Developer Kit |
| **Architecture** | aarch64 (ARM64) |
| **CPU** | 12× Cortex-A78AE @ 2201.6 MHz (4 cores per cluster, 1 thread/core) |
| **GPU/Accelerator** | Orin (nvgpu), driver 540.4.0 |
| **Storage** | 59.3 GB eMMC (`mmcblk0`) + 119.2 GB NVMe (`nvme0n1`, Fanxiang S501) |
| **Network** | `eno1` — 1000 Mb/s Ethernet (nvethernet), MAC `48:b0:2d:78:aa:6a` |
| **Wireless** | Realtek RTL8822CE 802.11ac PCIe (currently down) |
| **BIOS** | 36.4.7-gcid-42132812 (2025-09-18) |
| **IP Address** | 192.168.1.128/24 |

---

## Roles

| State | Roles |
|-------|-------|
| **Defined (intent)** | `tier-2-deep-strategist`, `edge-ai-worker` |
| **Detected (reality)** | `tier-2-deep-strategist`, `edge-ai-worker` |
| **Future (planned)** | `vision-inference`, `ml-offload` |

No drift exists between defined and detected roles — the node is operating exactly as intended.

---

## What Is Installed & Configured

### 1. Baseline System Setup (`setup-agx-orin.yml`)

The Ansible playbook performs the following on first provisioning:

| Task | What It Does |
|------|--------------|
| **Passwordless sudo** | Grants user `maynard` full NOPASSWD sudo via `/etc/sudoers.d/maynard` |
| **Static IP** | Sets `eno1` to 192.168.1.128/24, gateway 192.168.1.1, DNS 192.168.1.2 + 1.1.1.1 via NetworkManager (`nmcli`) |
| **Apt upgrade** | Updates package cache and applies safe upgrades |
| **CLI packages** | Installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv` |
| **CUDA environment** | Writes `/etc/profile.d/cuda.sh` exporting CUDA `PATH` and `LD_LIBRARY_PATH` |
| **Power mode** | Sets Jetson to MAXN (mode 0) via `nvpmodel -m 0` for maximum performance |
| **Docker** | Ensures Docker service is started and enabled at boot |

### 2. Systemd Units

| Unit | Purpose |
|------|---------|
| **`jetson-clocks.service`** | A `oneshot` unit that runs `/usr/bin/jetson_clocks` at boot to lock CPU/GPU clocks at maximum frequency. `RemainAfterExit=yes` keeps it in an "active" state. Triggered by `multi-user.target`. |
| **`llama-server.service`** | The llama.cpp CUDA inference server running the Qwen4-35B model. Ordered `After=network-online.target jetson-clocks.service` and `Wants=network-online.target`. Deployed via `deploy-agx-llamacpp-qwen4.yml`. |
| **`docker.service`** | Standard Docker daemon, enabled at boot. |

### 3. LLM Inference Service

| Property | Value |
|----------|-------|
| **Service name** | `llama-server` |
| **Unit file** | `/etc/systemd/system/llama-server.service` |
| **Port** | 8080 |
| **Model** | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| **State** | Running (detected) / Enabled (defined) |
| **Deploy playbook** | `deploy-agx-llamacpp-qwen4.yml` |
| **Binary location** | `/opt/llama.cpp/build/bin` |

---

## How It Is Deployed & Wired Together

### Deployment Flow

```
Control Plane (maynard-Z170N-Gaming-5)
        │
        │  SSH (Ansible)
        ▼
   agx-orin (192.168.1.128)
        │
        ├── setup-agx-orin.yml          ← baseline provisioning
        ├── deploy-agx-llamacpp-qwen4.yml  ← model + service deploy
        └── deploy_tier0_router.yml     ← binary artifact export
```

### Playbook Details

**`setup-agx-orin.yml`** — First-run baseline:
- Runs with `become: true` (root).
- Configures networking via `community.general.nmcli` module targeting the "Wired connection 1" profile on interface `eno1`.
- If network settings change, reloads the connection with `nmcli con up`.
- The `jetson-clocks.service` unit is created via a `copy` task with a `notify` handler that performs `daemon_reload`, enables, and starts the unit.

**`deploy-agx-llamacpp-qwen4.yml`** — Model deployment:
- Creates `/etc/systemd/system/llama-server.service` with the unit content inline.
- The service depends on `network-online.target` and `jetson-clocks.service`, ensuring clocks are locked and network is up before inference starts.

**`deploy_tier0_router.yml`** — Artifact distribution:
- Archives `/opt/llama.cpp/build/bin` on agx-orin into `/tmp/llama-bin-orin.tar.gz`.
- Fetches the archive to the control plane at `/tmp/llama-bin-orin.tar.gz` using `ansible.builtin.fetch`.
- This allows precompiled ARM64 llama-server binaries built on the Orin to be redistributed to other nodes (e.g., the tier-0 router).

### Data Flow & Port Map

| Port | Service | Direction | Notes |
|------|---------|-----------|-------|
| **22** | SSH | Inbound | Ansible control, admin access |
| **8080** | llama-server | Inbound | LLM inference API (OpenAI-compatible) |

### Service Dependencies (Boot Order)

```
multi-user.target
  └── jetson-clocks.service (oneshot, locks clocks)
        └── llama-server.service (After=jetson-clocks, network-online)
```

### Drift Status

The node reports **zero drift** — defined roles match detected roles, and the defined service (`llama-server` on port 8080) is confirmed running with the expected model loaded. The `drift_reason` field notes the node is present in inventory but no additional service discovery beyond llama-server has been recorded.

---

## Future Plans

| Planned Service | State | Notes |
|-----------------|-------|-------|
| `vision-model` | on-demand | Port and unit TBD (template variables in profile) |
| `vision-inference` role | future | Computer vision workloads |
| `ml-offload` role | future | ML training or batch inference offload |

---

## Summary

The `agx-orin` node is a fully provisioned, zero-drift edge AI worker. It runs a single high-capacity LLM (Qwen4-35B quantized) on port 8080 via a systemd-managed llama.cpp server, with CUDA-accelerated GPU inference on the Orin nvgpu. All configuration is declarative through Ansible, and the node's compiled binaries can be exported to other homelab nodes for cross-deployment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:32 UTC.*
