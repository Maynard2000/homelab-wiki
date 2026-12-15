# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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
| Detected (live) | *(none — node unreachable)* |
| Future (planned) | vision-inference, ml-offload |

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time, so detected roles and services are empty. The defined intent remains authoritative.

---

## Configuration & Components

### Services

Three services are defined and enabled on `agx-orin`:

| Service | Port | Systemd Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned as on-demand, with port and unit still templated in the inventory.

### Loaded Model

The `llama-server` instance runs:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a **35-billion-parameter** Mixture-of-Experts model (Qwen4-35B-A3B) quantised to **IQ4_XS** format, split across two GGUF shards. The model path on disk is `/opt/models/UD-IQ4_XS/`.

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to **MAXN** (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking.

A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures clocks are re-locked on every boot after `multi-user.target`.

### CUDA Environment

CUDA paths are configured globally via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

This ensures all shells and systemd services inherit the correct CUDA binary and library paths.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for user `maynard` |
| Network | Static DHCP reservation via `nmcli` on `eno1` |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA | `/etc/profile.d/cuda.sh` for PATH + LD_LIBRARY_PATH |
| Power | `nvpmodel -m 0` + `jetson-clocks.service` |
| Docker | Started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook deploys the **llama-server systemd unit** tailored for the Architect role:

| Variable | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65 536 tokens |
| Service user | `maynard` |

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` to guarantee maximum clocks before inference starts.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP (REST) |
| 8002 | raphael-rag | HTTP (API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Systemd Units Summary

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (`multi-user.target`) |
| `llama-server.service` | long-running | Boot / manual |
| `qdrant.service` | long-running | Boot / manual |
| `raphael-rag.service` | long-running | Boot / manual |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **nvgpu** | NVIDIA GPU kernel driver for Tegra-based SoCs (Jetson line) |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved knowledge from a vector store |
| **GGUF** | File format for llama.cpp models; stores weights + metadata in a single file |
| **IQ4_XS** | A quantisation scheme (4-bit, extra-small) that reduces model size at some quality cost |
| **MoE** | Mixture of Experts — architecture where only a subset of parameters activates per token |
| **MAXN** | Maximum Performance power mode on Jetson (mode 0) |
| **nvpmodel** | NVIDIA CLI tool to switch Jetson power modes |
| **jetson_clocks** | NVIDIA CLI tool to lock CPU/GPU/memory clocks at maximum frequency |
| **nmcli** | Command-line interface for NetworkManager (connection management) |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU acceleration |
| **LD_LIBRARY_PATH** | Environment variable telling the dynamic linker where to find shared libraries |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks) |
| **Drift** | Discrepancy between defined intent and detected reality in IaC |
| **IaC

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:03 PM EST.*
