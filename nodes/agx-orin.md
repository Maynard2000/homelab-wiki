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
| **Clock lock** | Creates `jetson-clocks.service` to lock clocks at boot |
| **Docker** | Ensures Docker daemon is started and enabled |

### 2. LLM Inference Service (`llama-server.service`)

The primary workload on this node is a **llama.cpp inference server** serving a large language model:

- **Service unit:** `llama-server.service` (systemd, enabled)
- **Port:** `8080`
- **Active model:** `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **State:** Running and detected as active

This is a quantized GGUF model (IQ4_XS quantization) split across two shards, running with CUDA-accelerated GPU inference on the Orin's integrated GPU.

### 3. Planned: Vision Model Service

A future `vision-model` service is planned for on-demand deployment (port and unit defined in inventory variables but not yet active).

---

## How It Is Deployed & Wired Together

### Network Configuration

The node uses a static IP assignment via NetworkManager:

- **Interface:** `eno1` (NVIDIA Ethernet, nvethernet driver)
- **IP:** `192.168.1.128/24`
- **Gateway:** `192.168.1.1`
- **DNS:** `192.168.1.2`, `1.1.1.1`
- **Connection name:** "Wired connection 1"

### Systemd Units

| Unit | Purpose |
|------|---------|
| `jetson-clocks.service` | Oneshot; locks CPU/GPU clocks to max at boot |
| `llama-server.service` | Long-running LLM inference on port 8080 |
| `docker.service` | Container runtime (enabled at boot) |

### Data Flow

1. **Control plane** (homelab orchestrator) sends inference requests to `agx-orin:8080`
2. **llama-server** loads the Qwen4-35B model from NVMe storage into GPU memory
3. **CUDA runtime** accelerates matrix operations on the Orin GPU
4. Responses stream back to the orchestrator over the local 1 Gb/s Ethernet link

### Ansible Management

The node is provisioned and maintained through `homelab-iac/playbooks/setup-agx-orin.yml`. The playbook is idempotent — re-running it will only apply changes if the system state has drifted. The `jetson-clocks.service` is managed via a handler that triggers `daemon_reload` and enables the unit on first run.

### Drift Status

The node reports **zero drift** — defined roles match detected roles, and the service state (active) matches between intent and reality. The `drift_reason` field notes that no independent service discovery has been recorded beyond the baseline check, but all observed states align with the operator's intent.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:40 AM EST.*
