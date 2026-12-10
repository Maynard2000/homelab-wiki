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
| **IP Address** | `agx-orin` (`192.168.1.128`) |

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
| **Clock lock** | Creates `jetson-clocks.service` to lock clocks at max on boot |
| **Docker** | Ensures Docker daemon is started and enabled |

### 2. LLM Inference Service

The node runs **llama-server** as a systemd-managed service:

- **Unit:** `llama-server.service`
- **Port:** `8080`
- **State:** enabled and running
- **Loaded model:** `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

This is the node's primary workload — a quantized Qwen4 35B MoE model served via llama.cpp with CUDA GPU acceleration on the Orin's integrated GPU.

### 3. Future: Vision Model

A vision model service is planned (`vision-model`) in on-demand state. It is not yet deployed.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Inventory registration** — `agx-orin` is registered in `profile_infra.yaml` with its endpoint, hardware specs, and role definitions.
2. **Ansible provisioning** — `setup-agx-orin.yml` targets `hosts: agx-orin` with `become: true`, applying network config, packages, CUDA paths, power settings, and Docker.
3. **Systemd services** — Two custom units run on the node:
   - `jetson-clocks.service` — oneshot unit locking CPU/GPU clocks to maximum after `multi-user.target`
   - `llama-server.service` — long-running inference server on port 8080

### Network & Data Flow

- **Inbound:** The orchestrator reaches `agx-orin` at `192.168.1.128:8080` over the local 1 Gb/s Ethernet segment.
- **SSH:** Standard port 22 for Ansible management and operator access.
- **Outbound:** DNS resolves via `192.168.1.2` (Pi-hole) and `1.1.1.1`; gateway at `192.168.1.1`.

### Key Systemd Units

| Unit | Type | Purpose |
|------|------|---------|
| `jetson-clocks.service` | oneshot | Lock clocks to max perf on boot |
| `llama-server.service` | long-running | LLM inference on :8080 |
| `docker.service` | long-running | Container runtime (enabled) |

### Drift Status

The node reports **zero drift** — defined roles match detected roles, and the service state (active) matches intent. The `drift_reason` field notes that no independent service discovery has been recorded yet, but the detected state aligns with defined state.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:22 PM EST.*
