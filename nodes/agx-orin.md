# Node Deep-Dive: agx-orin

## Overview

The **NVIDIA Jetson AGX Orin Developer Kit** (`agx-orin`) is a tier-2 edge AI node in the homelab, serving as a deep-strategist and edge-ai-worker. It runs a large language model inference server (llama.cpp) on ARM64 hardware with CUDA-accelerated GPU inference, and is fully managed via Ansible playbooks from the control plane.

---

## Hardware Specifications

| Component | Detail |
|-----------|--------|
| **Model** | NVIDIA Jetson AGX Orin Developer Kit |
| **Architecture** | aarch64 (ARM64) |
| **CPU** | 12× Cortex-A78AE @ 2201.6 MHz (4 cores/cluster, 1 thread/core) |
| **GPU/Accelerator** | Orin (nvgpu), driver 540.4.0 |
| **Storage** | 59.3 GB eMMC (`mmcblk0`) + 119.2 GB NVMe (`nvme0n1`, Fanxiang S501) |
| **Network** | `eno1` — 1000 Mb/s Ethernet (nvethernet) |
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
| **Baseline packages** | Installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv` |
| **CUDA paths** | Writes `/etc/profile.d/cuda.sh` to export `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda` |
| **Power mode** | Sets Jetson to MAXN (mode 0) via `nvpmodel -m 0` |
| **Clock locking** | Creates `jetson-clocks.service` (oneshot) to run `jetson_clocks` at boot |
| **Docker** | Ensures Docker daemon is started and enabled |

### 2. LLM Inference Service (`deploy-orin-llm.yml`)

A dedicated playbook deploys the llama.cpp inference server:

- **Service name:** `llama-server`
- **Systemd unit:** `llama-server.service`
- **Port:** `8080`
- **Model:** `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **State:** enabled and running

---

## How It Is Wired Together

### Network Identity

| Node | IP / Endpoint |
|------|---------------|
| `agx-orin` | `192.168.1.128` |

The node is reachable over SSH on the standard port. Its Ethernet interface (`eno1`, MAC `48:b0:2d:78:aa:6a`) is the sole active network path at 1 Gb/s.

### Systemd Units

| Unit | Type | Purpose |
|------|------|---------|
| `jetson-clocks.service` | oneshot | Locks CPU/GPU clocks to max at boot |
| `llama-server.service` | long-running | LLM inference on port 8080 |
| `docker.service` | long-running | Container runtime (enabled) |

### Data Flow

1. **Control plane** (`maynard-Z170N-Gaming-5`) orchestrates tasks via SSH and Ansible.
2. **agx-orin** exposes an OpenAI-compatible API on `:8080` serving the Qwen4-35B model.
3. The orchestrator routes deep-strategy and edge-AI workloads to this node based on its `tier-2-deep-strategist` role.
4. Inference requests arrive on port 8080, are processed by llama.cpp with CUDA GPU acceleration, and responses return to the caller.

### Deployment Pipeline

- **IaC repo:** `~/homelab-iac`
- **Playbooks:** `setup-agx-orin.yml` (baseline), `deploy-orin-llm.yml` (LLM service)
- **Inventory:** `~/homelab-iac/inventory.json`
- **Profile:** `profile_infra.yaml` tracks defined/detected/future state with drift monitoring

---

## Future Plans

- **vision-inference** — On-demand vision model service (port/unit TBD)
- **ml-offload** — General ML workload offloading from tier-1 nodes

---

## Drift Status

**Drift: none.** Defined and detected states are in full alignment. The node is active, the LLM service is running with the expected model, and no unplanned services or configuration deviations have been recorded.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:22 AM EST.*
