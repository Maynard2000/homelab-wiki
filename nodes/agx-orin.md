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
| **`llama-server.service`** | The llama.cpp CUDA inference server running the Qwen4-35B model. Ordered `After=network-online.target jetson-clocks.service` and `Wants=network-online.target`. Deployed via `deploy-agx-llamacpp-qwen4.yml`. |
| **`docker.service`** | Standard Docker daemon, enabled at boot. |

### 3. LLM Inference Service

The node's primary workload is a **llama.cpp inference server** serving the **Qwen4-35B-A3B-UD-IQ4_XS** model (a 2-part GGUF quantized model: `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`).

| Property | Value |
|----------|-------|
| **Service name** | `llama-server` |
| **Port** | `8080` |
| **Systemd unit** | `llama-server.service` |
| **State** | Enabled, running |
| **Model** | Qwen4-35B-A3B-UD-IQ4_XS (IQ4_XS quantization) |
| **Binary location** | `/opt/llama.cpp/build/bin` |
| **Deploy playbook** | `deploy-agx-llamacpp-qwen4.yml` |

---

## How It Is Deployed & Wired Together

### Deployment Flow

```
Control Plane (maynard-Z170N-Gaming-5)
  │
  ├── setup-agx-orin.yml          ← Baseline provisioning
  │     • sudo, network, packages, CUDA, power mode, Docker
  │     • Creates jetson-clocks.service
  │
  ├── deploy-agx-llamacpp-qwen4.yml  ← LLM deployment
  │     • Creates llama-server.service
  │     • Starts inference on port 8080
  │
  └── deploy_tier0_router.yml     ← Artifact extraction
        • Archives /opt/llama.cpp/build/bin → /tmp/llama-bin-orin.tar.gz
        • Fetches archive to control plane for redistribution
```

### Boot Sequence & Dependencies

1. **`multi-user.target`** triggers `jetson-clocks.service` → locks CPU/GPU at max clocks
2. **`network-online.target`** ensures Ethernet is up (static IP on `eno1`)
3. **`llama-server.service`** starts after both above units complete, binding to port **8080**
4. **`docker.service`** runs independently, available for containerized workloads

### Network Data Flow

| Path | Protocol | Purpose |
|------|----------|---------|
| `192.168.1.128:8080` | HTTP | LLM inference API (OpenAI-compatible llama.cpp server) |
| Control plane → `agx-orin:22` | SSH | Ansible management, playbook execution |
| `eno1` → gateway `192.168.1.1` | Ethernet 1 Gb/s | Upstream connectivity |

### Cross-Node Integration

The `deploy_tier0_router.yml` playbook demonstrates that `agx-orin` also serves as a **build artifact source**: precompiled ARM64 llama-server binaries built on the Orin are archived and fetched to the control plane for deployment to other ARM64 nodes (e.g., `orin-nano`). This makes `agx-orin` a dual-purpose node — inference server *and* ARM64 build host.

### Drift Status

| Check | Result |
|-------|--------|
| Defined vs. Detected roles | ✅ No drift |
| Defined vs. Detected services | ✅ `llama-server` on port 8080 — matches |
| Overall status | **Active, no drift** |

---

## Summary

`agx-orin` is a fully provisioned, zero-drift edge AI node. It delivers CUDA-accelerated LLM inference (Qwen4-35B) on ARM64 hardware, is locked to maximum performance clocks at boot, and is entirely managed through declarative Ansible playbooks. Its binaries also feed the broader ARM64 deployment pipeline for other Jetson nodes in the fleet.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:38 AM EST.*
