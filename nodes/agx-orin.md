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
| **`llama-server.service`** | The llama.cpp CUDA inference server running the Qwen4-35B model. Ordered `After=network-online.target jetson-clocks.service` and `Wants=network-online.target`, ensuring clocks are locked and network is up before inference starts. |
| **`docker.service`** | Standard Docker daemon, enabled at boot. |

### 3. Inference Service (`deploy-agx-llamacpp-qwen4.yml`)

The deployment playbook creates `/etc/systemd/system/llama-server.service` with the following characteristics:

| Property | Value |
|----------|-------|
| **Description** | llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B) |
| **Port** | 8080 |
| **Model** | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| **State** | Enabled and running |
| **Dependencies** | `network-online.target`, `jetson-clocks.service` |

The model is a quantized GGUF file split across two shards (IQ4_XS quantization of a 35B-parameter Qwen4 model with 3B active parameters), stored on the NVMe drive for fast access.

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
        ├── deploy-agx-llamacpp-qwen4.yml  ← inference deployment
        └── deploy_tier0_router.yml   ← artifact packaging for tier-0
```

1. **Provisioning** — `setup-agx-orin.yml` runs first, establishing network, packages, CUDA paths, power mode, and the `jetson-clocks.service` unit. A handler reloads systemd and starts the clocks service immediately.

2. **Inference Deployment** — `deploy-agx-llamacpp-qwen4.yml` writes the `llama-server.service` unit file to `/etc/systemd/system/`, which starts the llama.cpp server on port 8080 serving the Qwen4-35B model.

3. **Artifact Distribution** — `deploy_tier0_router.yml` can archive `/opt/llama.cpp/build/bin` from agx-orin into `/tmp/llama-bin-orin.tar.gz` and fetch it to the control plane, enabling binary distribution to other ARM64 nodes.

### Service Dependency Chain

```
multi-user.target
  └── jetson-clocks.service (oneshot, locks clocks)
        └── llama-server.service (After=jetson-clocks, network-online)
              └── listens on :8080 → Qwen4-35B-A3B-UD-IQ4_XS
```

### Network Data Flow

| Path | Protocol | Purpose |
|------|----------|---------|
| Control plane → agx-orin:22 | SSH | Ansible management |
| Clients → agx-orin:8080 | HTTP | LLM inference API (OpenAI-compatible) |
| agx-orin → gateway (192.168.1.1) | — | Outbound internet |
| DNS resolution | UDP/53 | 192.168.1.2 (primary), 1.1.1.1 (fallback) |

### Status & Drift

The node's status is **active** with **no drift** — the detected state (llama-server running on port 8080 with Qwen4-35B model loaded) matches the defined intent exactly. Future services (`vision-model`, `ml-offload`) are planned but excluded from drift calculations.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:56 AM EST.*
