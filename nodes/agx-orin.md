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
| **`llama-server.service`** | The llama.cpp CUDA inference server running the Qwen4-35B model. Configured with `After=network-online.target jetson-clocks.service` and `Wants=network-online.target` to ensure clocks are locked and network is up before inference starts. |
| **`docker.service`** | Standard Docker daemon, enabled at boot. |

### 3. LLM Inference Service

| Property | Value |
|----------|-------|
| **Service name** | `llama-server` |
| **Unit file** | `/etc/systemd/system/llama-server.service` |
| **Port** | 8080 |
| **Model** | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| **State** | Running (detected) / Enabled (defined) |
| **Binary path** | `/opt/llama.cpp/build/bin` |

---

## How It Is Deployed & Wired Together

### Deployment Flow

```
Control Plane (Ansible)
  │
  ├─ setup-agx-orin.yml ──────────► Baseline: sudo, network, packages, CUDA, power, Docker
  │
  ├─ deploy-agx-llamacpp-qwen4.yml ► Writes llama-server.service, deploys model + binaries
  │
  └─ deploy_tier0_router.yml ─────► Archives /opt/llama.cpp/build/bin → fetches to control plane
```

### Network & Port Map

| Interface | IP | Role |
|-----------|----|------|
| `eno1` | 192.168.1.128/24 | Primary Ethernet — SSH, API, Ansible management |
| `llama-server` | `:8080` | LLM inference API endpoint (OpenAI-compatible) |

### Data Flow: Inference Request

1. Client sends request to `192.168.1.128:8080`
2. `llama-server.service` (systemd-managed) receives it
3. Inference runs on the Orin GPU via CUDA (driver 540.4.0)
4. Response returned over the same port

### Data Flow: Binary Distribution

The `deploy_tier0_router.yml` playbook can archive the compiled ARM64 llama-server binaries from `/opt/llama.cpp/build/bin` on agx-orin and fetch them back to the control plane (`/tmp/llama-bin-orin.tar.gz`). This enables cross-node binary reuse for other ARM64 targets.

### Service Dependency Chain

```
multi-user.target
  └─ jetson-clocks.service (oneshot: lock clocks)
       └─ llama-server.service (After=jetson-clocks.service, network-online.target)
```

The `llama-server` explicitly waits for both network connectivity and clock-locking before starting, ensuring maximum inference throughput from the first request.

### Drift Status

| Dimension | Defined | Detected | Drift |
|-----------|---------|----------|-------|
| Roles | tier-2-deep-strategist, edge-ai-worker | tier-2-deep-strategist, edge-ai-worker | **None** |
| Services | llama-server :8080 enabled | llama-server :8080 running | **None** |
| Overall | active | active | **None** |

The node is fully aligned with its declared intent. No remediation is required.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:37 UTC.*
