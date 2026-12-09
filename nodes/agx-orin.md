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
| **CUDA paths** | Writes `/etc/profile.d/cuda.sh` for PATH and LD_LIBRARY_PATH |
| **Power mode** | Sets Jetson to MAXN (mode 0) via `nvpmodel -m 0` |
| **Clock lock** | Creates `jetson-clocks.service` to lock clocks at max on boot |
| **Docker** | Ensures Docker daemon is started and enabled |

### 2. LLM Inference Service (`llama-server.service`)

The node runs a llama.cpp-based inference server on port **8080**, managed by a systemd unit named `llama-server.service`.

- **Model loaded:** `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Port:** 8080
- **State:** enabled and running (detected)

This is the primary service fulfilling the `tier-2-deep-strategist` role — handling complex reasoning tasks that benefit from the larger 35B-parameter model with quantized weights.

### 3. Future: Vision Model (planned)

A `vision-model` service is planned for on-demand activation. Port and unit details are templated in inventory and not yet deployed.

---

## How It Is Deployed & Wired Together

### Network Configuration

- **Interface:** `eno1` (driver: `nvethernet`)
- **Static IP:** 192.168.1.128/24
- **Gateway:** 192.168.1.1
- **DNS:** 192.168.1.2, 1.1.1.1
- **Connection name:** "Wired connection 1" (NetworkManager)

### Systemd Units

| Unit | Purpose |
|------|---------|
| `jetson-clocks.service` | Oneshot; locks CPU/GPU clocks to max performance at boot |
| `llama-server.service` | Runs the Qwen4-35B inference server on port 8080 |
| `docker.service` | Container runtime (enabled, started) |

### Data Flow

1. **Control plane** (orchestrator) sends inference requests to `agx-orin:8080`
2. **llama-server** loads the Qwen4-35B GGUF model (split across 2 shards) into GPU memory via CUDA
3. Responses stream back to the orchestrator for further routing or user delivery

### Deployment Pipeline

- **Inventory:** Node registered in `profile_infra.yaml` with full hardware specs, roles, and service definitions
- **Provisioning:** `setup-agx-orin.yml` Ansible playbook handles first-boot configuration
- **State tracking:** `defined` vs `detected` roles and services are compared for drift — currently **zero drift**

---

## Service Summary

| Service | Port | Model |
|---------|------|-------|
| `llama-server` | 8080 | Qwen4-35B-A3B-UD-IQ4_XS |

The node is healthy, fully aligned with its intended role, and ready to accept deep-reasoning workloads from the orchestrator.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:33 AM EST.*
