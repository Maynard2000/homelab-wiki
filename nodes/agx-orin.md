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
| **`llama-server.service`** | The llama.cpp CUDA inference server running the Qwen4-35B model. Ordered `After=network-online.target jetson-clocks.service` so clocks are locked and network is up before inference starts. |
| **`docker.service`** | Standard Docker daemon, enabled at boot. |

### 3. LLM Inference Service

The node runs **llama-server** on port **8080**, serving the model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. This is the primary workload and the reason the node exists in the homelab.

---

## How It Is Deployed & Wired Together

### Deployment Flow

```
Control Plane (maynard-Z170N-Gaming-5)
        │
        │  SSH (Ansible)
        ▼
   agx-orin (192.168.1.128)
        │
        ├── setup-agx-orin.yml        ← baseline provisioning
        ├── deploy-agx-llamacpp-qwen4.yml  ← model + service deploy
        └── deploy_tier0_router.yml   ← binary artifact packaging
```

### Playbook Details

**`setup-agx-orin.yml`** — First-run baseline. Runs with `become: true` (root). Configures networking, installs build tools, sets power mode, creates the `jetson-clocks.service` unit, and enables Docker. A handler reloads systemd and starts `jetson-clocks` if the unit file changes.

**`deploy-agx-llamacpp-qwen4.yml`** — Deploys the inference workload. Creates `/etc/systemd/system/llama-server.service` with the unit definition that depends on both `network-online.target` and `jetson-clocks.service`. This ensures the GPU is clocked at max and the network stack is ready before the model begins serving.

**`deploy_tier0_router.yml`** — Uses `agx-orin` as a build host. Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz`, then fetches it to the control plane. This means the AGX Orin compiles llama.cpp natively for ARM64, and the resulting binaries are distributed to other nodes (specifically the tier-0 router) from the control plane.

### Data Flow & Port Map

| Service | Port | Protocol | Access |
|---------|------|----------|--------|
| **llama-server** | 8080 | HTTP | Inference API (OpenAI-compatible) |
| **SSH** | 22 | TCP | Ansible management |

The llama-server exposes an HTTP API on port 8080. Other nodes in the homelab (such as `maynard-Z170N-Gaming-5` running its own llama-server on port 8080 with `qwen2.5-coder-14b`) can route requests to this node for deeper reasoning tasks befitting its `tier-2-deep-strategist` role.

### Build Artifact Path

```
/opt/llama.cpp/build/bin  (compiled on agx-orin)
        │
        │  ansible.builtin.archive → /tmp/llama-bin-orin.tar.gz
        │
        ▼  ansible.builtin.fetch
/tmp/llama-bin-orin.tar.gz  (control plane)
        │
        ▼  distributed to other nodes
   tier-0 router, etc.
```

---

## Drift & Status Summary

| Field | Value |
|-------|-------|
| **Defined status** | active |
| **Detected status** | active |
| **Drift** | none |
| **Loaded model** | `:8080` → `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

The node is fully aligned with its declared intent. No unplanned services, no missing units, no configuration drift detected.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:33 UTC.*
