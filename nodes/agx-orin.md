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
| **`llama-server.service`** | The llama.cpp CUDA inference server running the Qwen4-35B model. Ordered `After=network-online.target jetson-clocks.service` and `Wants=network-online.target`. Deployed by the `deploy-agx-llamacpp-qwen4.yml` playbook. |
| **`docker.service`** | Standard Docker daemon, enabled at boot. |

### 3. LLM Inference Service

| Attribute | Value |
|-----------|-------|
| **Service name** | `llama-server` |
| **Port** | 8080 |
| **Unit file** | `/etc/systemd/system/llama-server.service` |
| **Model loaded** | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| **State** | Running (detected) / Enabled (defined) |
| **Binary location** | `/opt/llama.cpp/build/bin` |

---

## What Each Service Does in Plain English

### `jetson-clocks.service`

At every boot, this unit pins the CPU and GPU to their maximum clock speeds. Without it, the Jetson's dynamic voltage/frequency scaling would throttle performance during inference bursts. It runs once (`oneshot`), then stays marked active so systemd doesn't re-trigger it.

### `llama-server.service`

This is the workhorse. It runs **llama.cpp** compiled with CUDA support, serving the **Qwen4-35B-A3B** model (a quantized GGUF split across two shards) on port **8080**. Any client on the network can hit `http://192.168.1.128:8080` with OpenAI-compatible API requests to get completions. The model is a 35-billion-parameter mixture-of-experts variant quantized to IQ4_XS, balancing quality against the Orin's 64 GB unified memory.

### Docker

Docker is enabled for containerized workloads. While no containers are currently documented as running, its presence supports future workloads (e.g., the planned `vision-inference` role).

---

## How It Is Deployed & Wired Together

### Deployment Flow

```
Control Plane (maynard-Z170N-Gaming-5)
        │
        │  Ansible over SSH (port 22)
        ▼
   agx-orin (192.168.1.128)
        │
        ├── setup-agx-orin.yml          ← baseline provisioning
        ├── deploy-agx-llamacpp-qwen4.yml  ← LLM service deployment
        └── deploy_tier0_router.yml     ← binary artifact packaging
```

### Playbook Details

| Playbook | Target | Key Actions |
|----------|--------|-------------|
| `setup-agx-orin.yml` | `hosts: agx-orin`, `become: true` | Sudo, network, packages, CUDA env, power mode, jetson-clocks unit, Docker |
| `deploy-agx-llamacpp-qwen4.yml` | `hosts: agx-orin` | Writes `/etc/systemd/system/llama-server.service` with `After=network-online.target jetson-clocks.service` |
| `deploy_tier0_router.yml` | `hosts: agx-orin` | Archives `/opt/llama.cpp/build/bin` → `/tmp/llama-bin-orin.tar.gz`, then fetches it to the control plane for redistribution |

### Network & Port Map

| Interface | Protocol | Port | Service | Direction |
|-----------|----------|------|---------|-----------|
| `eno1` | TCP | 22 | SSH (Ansible management) | Inbound from control plane |
| `eno1` | TCP | 8080 | llama-server (LLM API) | Inbound from any homelab client |

### Data Flow for Inference

1. **Client** sends an HTTP request to `192.168.1.128:8080`.
2. **llama-server** (systemd-managed) receives the request, processes it through the Qwen4-35B model on the Orin GPU via CUDA.
3. **Response** is returned over HTTP to the client.

### Dependency Chain at Boot

```
multi-user.target
  └── jetson-clocks.service (oneshot: lock clocks)
        └── llama-server.service (After=network-online.target, jetson-clocks.service)
              └── listens on :8080
```

The `llama-server` unit explicitly waits for both network connectivity and clock-locking before starting, ensuring stable inference from the first request.

### Binary Distribution

The `deploy_tier0_router.yml` playbook treats `agx-orin` as a **build source** for ARM64 llama.cpp binaries. It archives the compiled binaries from `/opt/llama.cpp/build/bin` and fetches them to the control plane, where they can be redistributed to other ARM64 nodes (e.g., `orin-nano`). This avoids redundant compilation on each device.

---

## Drift & Health Status

| Check | Result |
|-------|--------|
| **Defined vs. Detected roles** | ✅ No drift |
| **Defined vs. Detected services** | ✅ `llama-server` on port 8080 — matches |
| **Overall status** | Active (defined, detected, future all agree) |
| **Drift reason** | None — node present in inventory, service discovery confirms running state |

The node is healthy, fully aligned with its declared intent, and ready for future role expansion (`vision-inference`, `ml-offload`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:16 AM EST.*
