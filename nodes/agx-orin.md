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
| **`llama-server.service`** | The llama.cpp CUDA inference server running the Qwen4-35B model. Ordered `After=network-online.target jetson-clocks.service` so clocks are locked and network is up before inference starts. |
| **`docker.service`** | Standard Docker daemon, enabled at boot. |

### 3. LLM Inference Service

| Property | Value |
|----------|-------|
| **Service name** | `llama-server` |
| **Unit file** | `/etc/systemd/system/llama-server.service` |
| **Port** | `8080` |
| **Model** | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| **State** | Running (detected) / Enabled (defined) |
| **Deployed by** | `deploy-agx-llamacpp-qwen4.yml` playbook |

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
        ├── deploy-agx-llamacpp-qwen4.yml  ← LLM service deployment
        └── deploy_tier0_router.yml   ← binary artifact packaging
```

### Playbook Details

**`setup-agx-orin.yml`** — First-run baseline. Runs with `become: true` (root). Configures networking via `community.general.nmcli`, installs build tooling, writes CUDA environment variables, sets power mode to MAXN, creates the `jetson-clocks.service` unit, and ensures Docker is running. A handler reloads systemd and starts `jetson-clocks.service` if the unit file changes.

**`deploy-agx-llamacpp-qwen4.yml`** — Deploys the Qwen4-35B inference server. Creates `/etc/systemd/system/llama-server.service` with ordering dependencies on `network-online.target` and `jetson-clocks.service`, ensuring the GPU is clocked at max and the network stack is ready before the model loads.

**`deploy_tier0_router.yml`** — Packages precompiled ARM64 llama-server binaries from `/opt/llama.cpp/build/bin` into a tarball (`/tmp/llama-bin-orin.tar.gz`) and fetches them to the control plane. This allows the AGX Orin's compiled binaries to be redistributed to other ARM64 nodes (e.g., `orin-nano`) without recompiling.

### Data Flow & Port Map

| Source | Destination | Port | Protocol | Purpose |
|--------|-------------|------|----------|---------|
| Control plane | agx-orin | 22 | SSH | Ansible management |
| Any client | agx-orin:8080 | 8080 | HTTP | LLM inference API (OpenAI-compatible) |
| agx-orin | Control plane | — | SSH (fetch) | Binary artifact retrieval |

### Service Dependencies at Boot

```
multi-user.target
  └── jetson-clocks.service (oneshot: lock clocks)
        └── llama-server.service (After=network-online.target, jetson-clocks.service)
  └── docker.service
```

The `llama-server.service` explicitly declares `Wants=network-online.target` and `After=network-online.target jetson-clocks.service`, guaranteeing that:
1. The network interface is configured and reachable before the server binds to port 8080.
2. CPU/GPU clocks are pinned at maximum before the model begins loading into VRAM.

---

## Drift Status

| Check | Result |
|-------|--------|
| **Defined vs. Detected roles** | ✅ No drift |
| **Defined vs. Detected services** | ✅ `llama-server` on port 8080 — matches |
| **Overall status** | **Active** — no drift recorded |

The node is fully aligned with its declared intent. Future services (`vision-model`, `ml-offload`) are planned but excluded from drift calculations.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:30 UTC.*
