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

The primary workload on this node is a **llama.cpp inference server** serving a quantized Qwen4-35B model:

- **Unit:** `llama-server.service` (systemd, enabled)
- **Port:** `8080`
- **Model:** `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **State:** Running and detected active

This service exposes an OpenAI-compatible API on port 8080, allowing the orchestrator and other homelab agents to route deep-reasoning tasks to this node.

### 3. Future: Vision Model (Planned)

A `vision-model` service is defined as a future addition with state `on-demand`. This aligns with the planned `vision-inference` role and will handle multimodal workloads when deployed.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Inventory registration** — `agx-orin` is registered in `profile_infra.yaml` with its endpoint, hardware specs, and role definitions.
2. **Ansible provisioning** — `setup-agx-orin.yml` is executed against the `agx-orin` host group, applying baseline configuration (networking, packages, CUDA, power management, Docker).
3. **Systemd services** — `jetson-clocks.service` locks CPU/GPU clocks at boot for maximum inference throughput. `llama-server.service` starts the LLM inference endpoint.
4. **Discovery** — The homelab discovery process probes the node, confirms roles match defined intent, and records the loaded model on port 8080.

### Network & Data Flow

- **Inbound:** The orchestrator connects to `agx-orin` at `192.168.1.128:8080` for LLM inference requests.
- **SSH:** Standard port 22 for Ansible management and remote access.
- **Outbound:** DNS resolves via `192.168.1.2` and `1.1.1.1`; gateway at `192.168.1.1`.

### Key Systemd Units

- `jetson-clocks.service` — oneshot, locks clocks after `multi-user.target`
- `llama-server.service` — long-running, serves Qwen4-35B on port 8080
- `docker.service` — container runtime, enabled at boot

### Drift Status

**Drift: None.** Defined and detected states are fully aligned. The node is active, serving its intended model, with no configuration gaps.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:52 PM EST.*
