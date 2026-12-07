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
| **`llama-server.service`** | The llama.cpp CUDA inference server for the Qwen4-35B model. Configured with `After=network-online.target jetson-clocks.service` and `Wants=network-online.target` to ensure clocks are locked and network is available before inference starts. |
| **`docker.service`** | Standard Docker daemon, enabled at boot. |

### 3. LLM Inference Service

The node runs **llama-server** on **port 8080**, serving the model:

> `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

This is a quantized GGUF model split across two shards, running with CUDA GPU acceleration on the Orin's integrated GPU. The service is defined as `enabled` in the infrastructure profile and confirmed `running` by discovery.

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
  │     • Creates /etc/systemd/system/llama-server.service
  │     • Configures Qwen4-35B model serving on :8080
  │
  └─► deploy_tier0_router.yml     ← Artifact distribution
        • Archives /opt/llama.cpp/build/bin → tar.gz
        • Fetches archive to control plane for redistribution
```

### Boot Sequence & Dependencies

1. **`multi-user.target`** triggers `jetson-clocks.service` → locks CPU/GPU to max clocks
2. **`network-online.target`** ensures Ethernet is up
3. **`llama-server.service`** starts only after both above complete (`After=` ordering)

### Network & Ports

| Port | Service | Protocol |
|------|---------|----------|
| **8080** | llama-server (Qwen4-35B inference) | HTTP (OpenAI-compatible API) |
| **22** | SSH (Ansible management) | SSH |

### Data Flow

- **Inbound**: HTTP requests to `192.168.1.128:8080` are served by llama-server using the Qwen4-35B model on CUDA.
- **Outbound (management)**: Ansible control plane SSHes in on port 22 for configuration and discovery.
- **Artifact distribution**: The `deploy_tier0_router.yml` playbook can archive compiled llama.cpp binaries from `/opt/llama.cpp/build/bin` and fetch them to the control plane for deployment to other ARM64 nodes.

### Infrastructure Profile Summary

| Field | Value |
|-------|-------|
| **Status (defined)** | active |
| **Status (detected)** | active |
| **Drift** | none |
| **Loaded models** | `:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| **Future services** | `vision-model` (on-demand, port/unit TBD) |

---

## Key Takeaways

- The AGX Orin is a **self-contained edge inference node** — no external dependencies for model serving.
- All configuration is **declarative and reproducible** via three Ansible playbooks.
- The node is **zero-drift**: what's defined matches what's running.
- Future expansion paths include **vision inference** and **ML offload** workloads, both planned but not yet deployed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:53 PM EST.*
