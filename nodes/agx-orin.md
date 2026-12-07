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
| **`llama-server.service`** | The llama.cpp CUDA inference server for the Qwen4-35B model. Ordered `After=network-online.target` and `After=jetson-clocks.service`, ensuring clocks are locked and network is up before inference begins. |
| **`docker.service`** | Standard Docker daemon, enabled at boot. |

### 3. LLM Inference Service

The node runs **llama-server** on **port 8080**, serving the model:

> `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

This is a quantized GGUF model split across two shards, running with CUDA GPU acceleration on the Orin's integrated GPU. The service is defined as `enabled` in the profile and confirmed `running` in detection — no drift.

---

## How It Is Deployed & Wired Together

### Deployment Flow

```
Control Plane (Ansible)
  │
  ├─► setup-agx-orin.yml          ← Baseline provisioning
  │     • sudo, network, packages, CUDA, power mode, Docker
  │     • Creates jetson-clocks.service
  │
  ├─► deploy-agx-llamacpp-qwen4.yml  ← Model deployment
  │     • Creates /etc/systemd/system/llama-server.service
  │     • Configures Qwen4-35B inference on port 8080
  │
  └─► deploy_tier0_router.yml     ← Artifact distribution
        • Archives /opt/llama.cpp/build/bin → tar.gz
        • Fetches archive to control plane for redistribution
```

### Boot Sequence & Dependencies

```
multi-user.target
  └─► jetson-clocks.service (oneshot: lock clocks)
        └─► llama-server.service (After=jetson-clocks, network-online)
              └─► Listening on :8080 with Qwen4-35B model loaded
```

The ordering is deliberate: `jetson-clocks` must complete before `llama-server` starts, ensuring the GPU and CPU are at maximum frequency before the model begins serving inference requests. Network connectivity is also required (`network-online.target`).

### Network & Data Flow

| Path | Detail |
|------|--------|
| **Inbound** | HTTP requests to `192.168.1.128:8080` (llama-server API) |
| **Outbound** | Gateway 192.168.1.1, DNS via 192.168.1.2 and 1.1.1.1 |
| **Model storage** | GGUF shards stored on NVMe (`nvme0n1`, 119.2 GB Fanxiang S501) |
| **Build artifacts** | Compiled binaries at `/opt/llama.cpp/build/bin`, packaged and fetched by `deploy_tier0_router.yml` |

### Cross-Node Integration

The `deploy_tier0_router.yml` playbook treats `agx-orin` as a **build source** for ARM64 llama-server binaries. It archives the compiled `/opt/llama.cpp/build/bin` directory into `/tmp/llama-bin-orin.tar.gz` and fetches it to the control plane — enabling binary distribution to other ARM64 nodes (like `orin-nano`) without recompilation.

### Future Services

The profile declares a planned `vision-model` service (on-demand state) aligned with the `vision-inference` and `ml-offload` future roles. These are excluded from drift calculations and represent roadmap intent only.

---

## Summary

The `agx-orin` node is a fully provisioned, zero-drift edge AI worker. It runs a single high-capacity LLM (Qwen4-35B) on port 8080 with CUDA acceleration, managed entirely through Ansible. The boot sequence is carefully ordered to maximize performance, and the node doubles as an ARM64 build artifact source for the broader homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:23 AM EST.*
