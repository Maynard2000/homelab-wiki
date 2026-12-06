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
| **`jetson-clocks.service`** | A `oneshot` unit that runs `/usr/bin/jetson_clocks` at boot to lock CPU/GPU clocks at maximum frequency. `RemainAfterExit=yes` keeps it in an "active" state. Triggered by a handler after the setup playbook writes it. |
| **`llama-server.service`** | The llama.cpp CUDA inference server running the Qwen4-35B model. Configured to start after `network-online.target` and `jetson-clocks.service`. |

### 3. Inference Service (`llama-server`)

| Property | Value |
|----------|-------|
| **Binary location** | `/opt/llama.cpp/build/bin` |
| **Port** | 8080 |
| **Model** | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (multi-part GGUF) |
| **State** | Enabled, running |
| **Drift** | None — defined and detected states match |

The service description reads: *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B)"*. It depends on network connectivity and the jetson-clocks unit being active before starting.

---

## How It Is Deployed & Wired Together

### Deployment Flow

```
Control Plane (maynard-Z170N-Gaming-5)
        │
        ├── setup-agx-orin.yml ──────► agx-orin (baseline: network, packages, CUDA, power, Docker)
        │
        ├── deploy-agx-llamacpp-qwen4.yml ──► agx-orin (builds llama.cpp, writes llama-server.service)
        │
        └── deploy_tier0_router.yml ──► agx-orin (archives /opt/llama.cpp/build/bin → fetches to control plane)
```

### Network & Data Flow

- **Inbound**: The `llama-server` listens on **port 8080** at `192.168.1.128`. Other nodes (e.g., `maynard-Z170N-Gaming-5`) can reach it for inference requests.
- **Binary distribution**: The `deploy_tier0_router.yml` playbook archives the compiled ARM64 llama-server binaries from agx-orin (`/opt/llama.cpp/build/bin` → `/tmp/llama-bin-orin.tar.gz`) and fetches them to the control plane. This allows the control plane to redistribute precompiled artifacts to other ARM64 nodes.
- **Gateway**: 192.168.1.1 (standard homelab router).
- **DNS**: Primary 192.168.1.2 (likely Pi-hole or internal resolver), secondary 1.1.1.1.

### Boot Sequence

1. System boots → `multi-user.target` reached
2. `jetson-clocks.service` fires → locks clocks to max performance
3. `network-online.target` reached → network available
4. `llama-server.service` starts → loads Qwen4-35B model, binds port 8080
5. Docker starts (enabled independently)

### Future Plans

A **vision-model** service is planned (on-demand state) but not yet deployed. This would add computer vision inference capabilities alongside the existing LLM workload, fulfilling the `vision-inference` and `ml-offload` future roles.

---

## Drift Status

| Metric | Value |
|--------|-------|
| **Defined status** | active |
| **Detected status** | active |
| **Drift** | **None** |

The node is fully aligned with its declared intent. The model loaded on port 8080 matches the expected `Qwen4-35B-A3B-UD-IQ4_XS` configuration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:40 UTC.*
