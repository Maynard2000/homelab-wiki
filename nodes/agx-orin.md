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
| **Storage** | 59.3 GB eMMC + 119.2 GB NVMe |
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
| **CUDA paths** | Writes `/etc/profile.d/cuda.sh` for PATH and LD_LIBRARY_PATH |
| **Power mode** | Sets Jetson to MAXN (mode 0) via `nvpmodel -m 0` |
| **Clock lock** | Creates `jetson-clocks.service` to lock clocks at boot |
| **Docker** | Ensures Docker daemon is started and enabled |

### 2. LLM Inference Service (`llama-server.service`)

The node runs **llama-server** as a systemd service on port **8080**, currently serving:

- **Model:** `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Unit:** `llama-server.service`
- **State:** enabled and running

This provides OpenAI-compatible API endpoints for deep reasoning tasks assigned by the orchestrator.

### 3. Future: Vision Model Service

A `vision-model` service is planned (on-demand) to support the `vision-inference` role, though it is not yet deployed.

---

## How It Is Deployed & Wired Together

### Network Configuration

- **IP:** 192.168.1.128/24
- **Gateway:** 192.168.1.1
- **DNS:** 192.168.1.2, 1.1.1.1
- **Interface:** `eno1` (nvethernet driver), MAC 48:b0:2d:78:aa:6a

### Systemd Units

| Unit | Purpose |
|------|---------|
| `jetson-clocks.service` | Locks CPU/GPU clocks to max on boot |
| `llama-server.service` | Runs LLM inference on port 8080 |
| `docker.service` | Container runtime (enabled) |

### Data Flow

1. **Orchestrator** (control plane) routes deep-strategist tasks to `agx-orin:8080`
2. **llama-server** loads the Qwen4-35B model and serves inference via HTTP API
3. **CUDA acceleration** leverages the Orin GPU for ARM64-native inference
4. **Discovery** periodically probes the node and confirms service state (no drift detected)

### Management

- **Provisioning:** Ansible playbook `setup-agx-orin.yml` from `homelab-iac` repo
- **Inventory:** Node registered in `profile_infra.yaml` with full hardware/service metadata
- **Monitoring:** Service discovery confirms `llama-server` running on port 8080 with expected model loaded

---

## Summary

`agx-orin` is a fully configured edge AI node running Qwen4-35B inference on ARM64 CUDA hardware. It serves as the homelab's deep-reasoning workhorse, managed entirely through infrastructure-as-code with zero configuration drift.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:27 AM EST.*
