# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG pipeline** (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

### Hardware Summary

| Spec | Value |
|---|---|
| Model | NVIDIA Jetson AGX Orin Dev Kit |
| Architecture | aarch64 |
| SoC | NVIDIA Jetson AGX Orin |
| Accelerator | Orin (nvgpu) |
| Init system | systemd |
| Container runtime | Docker |

### Role Assignments

| Category | Roles |
|---|---|
| Active (defined) | tier-2-deep-strategist, edge-ai-worker |
| Detected (live) | tier-2-deep-strategist, edge-ai-worker |
| Future (planned) | vision-inference, ml-offload |

No drift exists between defined and detected state — the node matches its intended configuration exactly.

---

## Configuration & Components

### Services

Three services run persistently on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit File | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled / running |
| raphael-rag | 8002 | `raphael-rag.service` | enabled / running |
| llama-server | 8080 | `llama-server.service` | enabled / running |

A future **vision-model** service is planned (on-demand state) but not yet deployed.

### Loaded Model

The `llama-server` instance serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model quantised at IQ4_XS precision, split across two shards. The model path on disk is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

### Network Configuration

The node is configured with a static IP via NetworkManager (`nmcli`):

| Setting | Value |
|---|---|
| Static IP | `192.168.1.128/24` |
| Gateway | `192.168.1.1` |
| DNS servers | `192.168.1.2`, `1.1.1.1` |
| Interface | `eno1` (Wired connection 1) |

### Power & Performance Tuning

The node runs at **maximum performance** through two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU/GPU/EMC frequencies to their maximum values, preventing dynamic downclocking.

A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures clock locking survives reboots:

```ini
[Unit]
Description=Lock Jetson AGX Orin clocks to maximum performance
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/usr/bin/jetson_clocks
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

### CUDA Environment

CUDA paths are configured system-wide via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

### Baseline Packages

The following packages are installed via the baseline setup playbook: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`. Docker is also enabled and started.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline: network, packages, CUDA, power, Docker |
| `tune-agx-architect.yml` | Role-specific: llama-server unit + model config |

### `setup-agx-orin.yml` — Baseline Configuration

This playbook performs initial provisioning:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
2. **Static IP** assignment on `eno1` using `community.general.nmcli`.
3. **APT cache refresh** and safe upgrades.
4. **Package installation** (CLI tools + build deps).
5. **CUDA environment** via `/etc/profile.d/cuda.sh`.
6. **Power mode** set to MAXN (`nvpmodel -m 0`).
7. **`jetson-clocks.service`** deployed and enabled for boot-time clock locking.
8. **Docker** started and enabled.

### `tune-agx-architect.yml` — Architect Role Tuning

This playbook configures `llama-server` for the tier-2 deep strategist role:

- **Binary**: `/opt/llama.cpp/build/bin/llama-server`
- **Model**: `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind**: `0.0.0.0:8080` (all interfaces)
- **Context size**: 65 536 tokens
- **Service user**: `maynard`
- **Power**: re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying the unit

The systemd unit is written to `/etc/systemd/system/llama-server.service` with a description identifying it as the "AGX Orin Qwen4-35B Architect" inference server.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Drift Status

The node reports **zero drift** — defined state, detected state, and future state all align at `active`. The loaded model on port 8080 matches the expected `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's "Automotive/Industrial GPU eXperience" product line for embedded AI computing |
| **SoC

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:00 AM EST.*
