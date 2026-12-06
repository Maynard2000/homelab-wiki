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
| **`llama-server.service`** | The llama.cpp CUDA inference server running the Qwen4-35B model. Ordered `After=network-online.target` and `After=jetson-clocks.service`, ensuring clocks are locked and network is up before inference starts. |
| **`docker.service`** | Standard Docker daemon, enabled at boot. |

### 3. LLM Inference Service

| Property | Value |
|----------|-------|
| **Service name** | `llama-server` |
| **Unit file** | `/etc/systemd/system/llama-server.service` |
| **Port** | `8080` |
| **Model** | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| **State** | Running (detected) / Enabled (defined) |
| **Binary path** | `/opt/llama.cpp/build/bin` |

The service description reads: *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B)"*. It depends on both network connectivity and the `jetson-clocks.service` completing before launch.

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
        ├── setup-agx-orin.yml        ← baseline provisioning
        ├── deploy-agx-llamacpp-qwen4.yml  ← model + service deployment
        └── deploy_tier0_router.yml   ← binary artifact packaging
```

### Playbook Details

**`setup-agx-orin.yml`** — First-run baseline:
- Targets `hosts: agx-orin` with `become: true`
- Configures networking via `community.general.nmcli` module
- If network settings change, reloads the connection with `nmcli con up`
- Creates `jetson-clocks.service` and triggers a handler (`daemon_reload` + `enable` + `start`)
- Ensures Docker is running

**`deploy-agx-llamacpp-qwen4.yml`** — Model deployment:
- Writes the `llama-server.service` unit file to `/etc/systemd/system/`
- Configures the service to run the Qwen4-35B-A3B model with CUDA acceleration
- Service ordering ensures `jetson-clocks.service` completes first

**`deploy_tier0_router.yml`** — Cross-node artifact sharing:
- Archives `/opt/llama.cpp/build/bin` on agx-orin into `/tmp/llama-bin-orin.tar.gz`
- Fetches the archive to the control plane via `ansible.builtin.fetch`
- This enables precompiled ARM64 llama-server binaries to be distributed to other ARM64 nodes (e.g., orin-nano)

### Data Flow & Port Map

| Source | Destination | Port | Protocol | Purpose |
|--------|-------------|------|----------|---------|
| Control plane | agx-orin | 22 | SSH | Ansible management |
| Homelab clients | agx-orin:8080 | 8080 | HTTP | LLM inference API (OpenAI-compatible) |
| agx-orin | Control plane | — | SSH (fetch) | Binary artifact retrieval |

### Service Dependency Chain at Boot

```
multi-user.target
  └── jetson-clocks.service (oneshot: lock clocks)
        └── llama-server.service (After=jetson-clocks, network-online)
              └── listens on :8080 with Qwen4-35B model loaded
```

### Drift Status

The node reports **zero drift** — defined roles match detected roles, and the defined service (`llama-server` on port 8080) matches the detected running state with the expected model. The node is fully aligned with its declared intent.

---

## Future Plans

| Planned Service | State | Notes |
|-----------------|-------|-------|
| `vision-model` | On-demand | Will add vision inference capability (port/unit TBD) |
| `ml-offload` role | Planned | Additional ML workloads to be assigned |

---

## Summary

The `agx-orin` node is a purpose-built edge AI inference server. It runs a single high-capacity LLM (Qwen4-35B) via llama.cpp with CUDA GPU acceleration, managed entirely through Ansible. The deployment is clean: baseline provisioning sets up networking, power, and tooling; a dedicated playbook deploys the model and service; and a cross-node playbook enables binary distribution to other ARM64 nodes in the fleet. The node is drift-free and operating at maximum performance with locked clocks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:18 UTC.*
