# Node Deep-Dive: agx-orin

## Overview

The **NVIDIA Jetson AGX Orin Developer Kit** (`agx-orin`) is a tier-2 edge AI node in the homelab, serving as a deep-strategist and edge-ai-worker. It runs a large language model inference server (llama.cpp) on ARM64 hardware with CUDA-accelerated GPU inference, and is fully managed via Ansible playbooks from the control plane.

---

## Hardware Specifications

| Component | Detail |
|-----------|--------|
| **Model** | NVIDIA Jetson AGX Orin Developer Kit |
| **Architecture** | aarch64 (ARM64) |
| **CPU** | 12× Cortex-A78AE @ 2201.6 MHz |
| **GPU/Accelerator** | Orin (nvgpu), driver 540.4.0 |
| **Storage** | 59.3 GB eMMC + 119.2 GB NVMe (Fanxiang S501) |
| **Network** | `eno1` — 1000 Mb/s Ethernet |
| **Wireless** | Realtek RTL8822CE 802.11ac (down) |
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
| **Passwordless sudo** | Grants user `maynard` full NOPASSWD sudo |
| **Static IP** | Sets `eno1` to 192.168.1.128/24 via NetworkManager |
| **Apt upgrade** | Updates package cache and applies safe upgrades |
| **CLI packages** | Installs curl, git, htop, tmux, cmake, build-essential, python3-venv |
| **CUDA paths** | Writes `/etc/profile.d/cuda.sh` with PATH and LD_LIBRARY_PATH |
| **Power mode** | Sets Jetson to MAXN (mode 0) via `nvpmodel -m 0` |
| **Clock locking** | Creates `jetson-clocks.service` to lock CPU/GPU clocks at boot |
| **Docker** | Ensures Docker daemon is started and enabled |

### 2. LLM Inference Service

The node runs a **llama.cpp server** as a systemd-managed service:

- **Service name:** `llama-server`
- **Systemd unit:** `llama-server.service`
- **Port:** `8080`
- **State:** enabled and running
- **Loaded model:** `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

This is the primary inference endpoint for the homelab's tier-2 deep-strategist workload. The model is a quantized Qwen4 35B (A3B architecture) in IQ4_XS format, split across two GGUF shards.

### 3. Future Services (Planned)

- **Vision model** — on-demand inference service (port/unit TBD via inventory variables)

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`homelab-iac/playbooks/setup-agx-orin.yml`) targets `hosts: agx-orin` with `become: true`
2. Network is configured first (static IP via `nmcli`), then packages, then CUDA environment
3. A custom `jetson-clocks.service` systemd unit is written to `/etc/systemd/system/` and enabled via handler
4. Docker is ensured running for containerized workloads

### Systemd Units on This Node

| Unit | Purpose |
|------|---------|
| `jetson-clocks.service` | Oneshot; locks CPU/GPU to max clocks at boot |
| `llama-server.service` | Runs llama.cpp inference on port 8080 |
| `docker.service` | Container runtime daemon |

### Network & Data Flow

- **Inbound:** The orchestrator reaches `agx-orin` at `192.168.1.128:8080` for LLM inference requests
- **Outbound:** DNS resolves via `192.168.1.2` (Pi-hole) and `1.1.1.1` (Cloudflare); gateway is `192.168.1.1`
- **SSH:** Standard port 22 for Ansible management and operator access

### Drift Status

The node reports **zero drift** — defined roles match detected roles, and the defined service (`llama-server` on port 8080) is confirmed running with the expected model loaded. The node is fully aligned with operator intent.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:46 PM EST.*
