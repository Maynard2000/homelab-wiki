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
| **`llama-server.service`** | The llama.cpp CUDA inference server running the Qwen4-35B model. Configured to start `After=network-online.target jetson-clocks.service` and `Wants=network-online.target`, ensuring clocks are locked and network is up before inference begins. |
| **`docker.service`** | Standard Docker daemon, enabled at boot. |

### 3. LLM Inference Service

The node runs **llama-server** on **port 8080**, serving the model:

> `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

This is a quantized GGUF model split across two shards, running with CUDA GPU acceleration on the Orin's integrated GPU. The service is defined as `enabled` in the profile and detected as `running` — no drift.

---

## How It Is Deployed & Wired Together

### Deployment Pipeline

All configuration flows from the **control plane** (`~/homelab-iac`) via Ansible:

```
Control Plane (maynard-Z170N-Gaming-5)
  └─ Ansible Playbooks
       ├─ setup-agx-orin.yml          → baseline provisioning
       ├─ deploy-agx-llamacpp-qwen4.yml → model + inference service
       └─ deploy_tier0_router.yml     → binary artifact packaging
```

**Step-by-step deployment flow:**

1. **`setup-agx-orin.yml`** runs first — configures networking, installs packages, sets power mode, creates `jetson-clocks.service`, enables Docker.
2. **`deploy-agx-llamacpp-qwen4.yml`** deploys the llama.cpp build and writes `/etc/systemd/system/llama-server.service` with the Qwen4-35B model configuration.
3. **`deploy_tier0_router.yml`** can package the compiled ARM64 llama-server binaries from `/opt/llama.cpp/build/bin` into a tarball (`/tmp/llama-bin-orin.tar.gz`) and fetch them to the control plane for redistribution to other ARM64 nodes.

### Service Dependency Chain

```
multi-user.target
  └─ jetson-clocks.service (oneshot: lock clocks)
       └─ llama-server.service (After=jetson-clocks.service, network-online.target)
            └─ listens on :8080 → Qwen4-35B-A3B-UD-IQ4_XS
```

The `llama-server.service` explicitly waits for both `network-online.target` and `jetson-clocks.service`, guaranteeing that:
- The GPU/CPU are at maximum clock speeds before inference starts
- Network connectivity is available for any model loading or API requests

### Network Data Flow

| Path | Protocol | Purpose |
|------|----------|---------|
| Control plane → `192.168.1.128:22` | SSH | Ansible management |
| Clients → `192.168.1.128:8080` | HTTP | LLM inference API (OpenAI-compatible) |
| `agx-orin` → gateway `192.168.1.1` | — | Outbound internet |

### Binary Distribution Role

The `agx-orin` also serves as a **build source** for other ARM64 nodes. The `deploy_tier0_router.yml` playbook archives the compiled llama.cpp binaries from `/opt/llama.cpp/build/bin` and fetches them to the control plane, enabling cross-node deployment without recompiling on each device.

---

## Drift Status

| Check | Result |
|-------|--------|
| **Roles** | ✅ No drift — defined matches detected |
| **Services** | ✅ No drift — `llama-server` defined on :8080, detected running on :8080 |
| **Overall status** | `active` (defined = detected) |

The node is healthy, fully aligned with its declared intent, and ready for future `vision-inference` and `ml-offload` workloads.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:03 AM EST.*
