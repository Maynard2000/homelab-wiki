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
| **`llama-server.service`** | The llama.cpp CUDA inference server for the Qwen4-35B model. Configured with `After=network-online.target jetson-clocks.service` and `Wants=network-online.target`, ensuring clocks are locked and network is up before inference begins. |
| **`docker.service`** | Standard Docker daemon, enabled at boot. |

### 3. LLM Inference Service

The node runs **llama-server** on port **8080**, serving the model:

> `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

This is a quantized GGUF model split across two shards, running with CUDA acceleration on the Orin GPU. The service is defined as `enabled` in the profile and detected as `running` — no drift.

---

## How It Is Deployed & Wired Together

### Deployment Flow

```
Control Plane (Ansible)
  │
  ├─ setup-agx-orin.yml          ← baseline provisioning
  │    • sudo, network, packages, CUDA, power mode, Docker
  │    • creates jetson-clocks.service
  │
  ├─ deploy-agx-llamacpp-qwen4.yml  ← inference deployment
  │    • creates llama-server.service
  │    • After=jetson-clocks.service (clock lock dependency)
  │
  └─ deploy_tier0_router.yml     ← artifact distribution
       • archives /opt/llama.cpp/build/bin → /tmp/llama-bin-orin.tar.gz
       • fetches archive to control plane for ARM64 SM87 deployment
```

### Boot Sequence & Dependencies

1. **`multi-user.target`** triggers `jetson-clocks.service` (oneshot) — locks CPU/GPU to max clocks
2. **`network-online.target`** ensures Ethernet is up
3. **`llama-server.service`** starts only after both above complete (`After=` + `Wants=`)

### Network & Ports

| Interface | Role | Status |
|-----------|------|--------|
| `eno1` (192.168.1.128/24) | Primary Ethernet, 1 Gb/s | Up |
| `wlP1p1s0` | WiFi (RTL8822CE) | Down |
| `can0`/`can1` | CAN bus (mttcan) | Down |
| `usb0`/`usb1` | USB networking | Down |
| `l4tbr0` | L4T bridge | Down |

**Service port:** `8080/tcp` — llama-server HTTP API endpoint.

### Data Flow

- **Inbound:** HTTP requests to `192.168.1.128:8080` hit the llama-server API for inference.
- **Outbound (build artifacts):** The control plane can archive compiled binaries from `/opt/llama.cpp/build/bin` and fetch them for redistribution to other ARM64 nodes (e.g., tier-0 router).
- **Model storage:** The Qwen4-35B GGUF model resides on local storage (NVMe preferred given 119.2 GB capacity).

### Drift Status

| Check | Result |
|-------|--------|
| Roles (defined vs detected) | ✅ Match |
| Service state (defined vs detected) | ✅ Match — `llama-server` enabled & running |
| Model loaded | ✅ `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on `:8080` |
| Overall drift | **None** |

---

## Future Plans

The profile declares two future roles not yet active:

- **`vision-inference`** — a vision model service (port/unit TBD via inventory variables), state: on-demand
- **`ml-offload`** — general ML offloading workloads

These are excluded from drift calculations and represent planned expansion of the node's capabilities.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:43 UTC.*
