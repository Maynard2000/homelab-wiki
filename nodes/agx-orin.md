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
| **`llama-server.service`** | The llama.cpp CUDA inference server running the Qwen4-35B model. Configured with `After=network-online.target jetson-clocks.service` to ensure clocks are locked and network is up before inference starts. |
| **`docker.service`** | Standard Docker daemon, enabled at boot. |

### 3. LLM Inference Service

The node runs **llama-server** on port **8080**, serving the model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. This is a quantized GGUF model split across two shards, optimized for the AGX Orin's CUDA-capable GPU. The service is defined as `enabled` in the profile and confirmed `running` in detection — zero drift.

---

## How It Is Deployed & Wired Together

### Deployment Pipeline

```
Control Plane (Ansible)
  │
  ├─ setup-agx-orin.yml          ← baseline provisioning
  │    └─ sudo, network, apt, CUDA, power mode, Docker, jetson-clocks.service
  │
  ├─ deploy-agx-llamacpp-qwen4.yml  ← LLM service deployment
  │    └─ writes /etc/systemd/system/llama-server.service
  │
  └─ deploy_tier0_router.yml     ← artifact extraction
       └─ archives /opt/llama.cpp/build/bin → fetches to control plane
```

### Data Flow & Port Map

| Port | Service | Protocol | Notes |
|------|---------|----------|-------|
| **22** | SSH | TCP | Ansible management, user `maynard` |
| **8080** | llama-server | HTTP | LLM inference API (Qwen4-35B) |

### Boot Sequence & Dependencies

1. **`multi-user.target`** triggers `jetson-clocks.service` (oneshot) — locks CPU/GPU to max clocks.
2. **`network-online.target`** ensures Ethernet is up (static IP on `eno1`).
3. **`llama-server.service`** starts only after both `network-online.target` and `jetson-clocks.service` are satisfied (`After=` + `Wants=` directives).

This ordering guarantees the model never starts serving requests before the GPU is at full clock speed and the network stack is ready.

### Cross-Node Integration

The `deploy_tier0_router.yml` playbook treats `agx-orin` as a **build source**: it archives the compiled ARM64 llama.cpp binaries from `/opt/llama.cpp/build/bin` and fetches them to the control plane. This means the AGX Orin's compiled artifacts can be redistributed to other ARM64 nodes in the fleet (e.g., `orin-nano`) without recompiling.

### Drift Status

| Dimension | Defined | Detected | Drift |
|-----------|---------|----------|-------|
| **Roles** | tier-2-deep-strategist, edge-ai-worker | tier-2-deep-strategist, edge-ai-worker | **None** |
| **Services** | llama-server :8080 enabled | llama-server :8080 running | **None** |
| **Status** | active | active | **None** |

The node is fully converged. Future planned services (`vision-model`, `ml-offload`) are excluded from drift calculations per the profile's state semantics.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:30 AM EST.*
