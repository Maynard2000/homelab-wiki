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
| **`llama-server.service`** | The llama.cpp CUDA inference server running the Qwen4-35B model. Configured with `After=network-online.target jetson-clocks.service` and `Wants=network-online.target`, ensuring clocks are locked and networking is up before inference starts. |
| **`docker.service`** | Standard Docker daemon, enabled at boot. |

### 3. LLM Inference Service

The node runs **llama-server** on port **8080**, serving the model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (a quantized Qwen4-35B model split across two GGUF shards). This is the primary workload — it provides deep-reasoning LLM inference leveraging the Orin GPU via CUDA.

| Property | Value |
|----------|-------|
| **Service name** | `llama-server` |
| **Systemd unit** | `llama-server.service` |
| **Port** | 8080 |
| **Model** | Qwen4-35B-A3B-UD-IQ4_XS (IQ4_XS quantization) |
| **State** | Running (detected) / Enabled (defined) |
| **Binary location** | `/opt/llama.cpp/build/bin` |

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
  ├─► deploy-agx-llamacpp-qwen4.yml  ← LLM deployment
  │     • Creates llama-server.service
  │     • Depends on: network-online.target, jetson-clocks.service
  │
  └─► deploy_tier0_router.yml     ← Binary export (reverse direction)
        • Archives /opt/llama.cpp/build/bin → /tmp/llama-bin-orin.tar.gz
        • Fetches archive to control plane for ARM64 artifact reuse
```

### Boot Sequence & Dependencies

1. **`multi-user.target`** triggers `jetson-clocks.service` → locks CPU/GPU to max clocks
2. **`network-online.target`** confirms network connectivity
3. **`llama-server.service`** starts only after both above complete (`After=` directive)

### Network & Data Flow

| Path | Detail |
|------|--------|
| **Inbound** | Clients reach `192.168.1.128:8080` for LLM inference (OpenAI-compatible API via llama-server) |
| **Outbound** | DNS via 192.168.1.2 and 1.1.1.1; gateway 192.168.1.1 |
| **Binary export** | Control plane can fetch compiled ARM64 llama.cpp binaries from `/opt/llama.cpp/build/bin` for deployment to other ARM64 nodes (e.g., tier-0 router) |

### Drift Status

The node reports **zero drift** — defined roles match detected roles, and the defined service (`llama-server` on port 8080, enabled) matches the detected state (running, serving Qwen4-35B). The node is fully aligned with operator intent.

---

## Future Plans

| Planned Service | State | Notes |
|-----------------|-------|-------|
| **vision-model** | on-demand | Will add vision inference capability (role: `vision-inference`) |
| **ml-offload** | planned | Additional ML workload offloading (role: `ml-offload`) |

These are tracked in `profile_infra.yaml` under the `future` key and excluded from drift calculations until actively deployed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:42 PM EST.*
