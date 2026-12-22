# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/glossary#qdrant)** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: none` — all defined services are detected as running and match intent.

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

---

## Configuration & Components

### Running Services

Three systemd-managed services run on `agx-orin`, all confirmed active with zero drift:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

The loaded model on port 8080 is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` — a 35-billion-parameter Qwen4 model using UD-IQ4_XS quantization, split into two GGUF shards.

### Power & Clock Configuration

The node runs at **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clock locking persists across reboots, triggered after `multi-user.target`.

### CUDA Environment

CUDA paths are configured globally via `/etc/profile.d/cuda.sh`:

```
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

This makes `nvcc` and CUDA runtime libraries available to all users and services without per-unit environment overrides.

### Baseline Packages

The `setup-agx-orin.yml` playbook installs the foundational toolchain: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, and `python3-venv`. These support both interactive administration and on-device compilation of llama.cpp.

---

## Deployment & Wiring

### Network Setup

The Ethernet interface `eno1` is configured via NetworkManager (`nmcli`) under the connection name **"Wired connection 1"** with DHCP (`method4: auto`). This allows Pi-hole to assign a consistent IP via DHCP reservation. The `setup-agx-orin.yml` playbook reloads the connection if settings change.

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**`setup-agx-orin.yml`** — Baseline provisioning:

| Task | Detail |
|---|---|
| Sudo | Passwordless sudo for user `maynard` |
| Network | DHCP on `eno1` via nmcli |
| Packages | apt update + safe upgrades + CLI tools |
| CUDA | `/etc/profile.d/cuda.sh` |
| Power | `nvpmodel -m 0` + `jetson_clocks` service |
| Docker | Ensure started and enabled |

**`tune-agx-architect.yml`** — LLM tuning for the Architect role:

| Variable | Value |
|---|---|
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |
| `service_user` | `maynard` |

This playbook re-applies MAXN power mode, then deploys the `llama-server.service` systemd unit with the Architect-role configuration — binding to all interfaces on port 8080 with 65K context.

### llama-server systemd Unit

The deployed unit (`/etc/systemd/system/llama-server.service`) is described as:

> *llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)*

It starts after `network.target`, runs as user `maynard`, and invokes the binary at `/opt/llama.cpp/build/bin/llama-server` with the model path and context size defined in the tuning playbook.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference (Qwen4-35B) |
| 8002 | raphael-rag | RAG API endpoint |
| 6333 | qdrant | Vector database |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for quantized LLMs |
| **UD-IQ4_XS** | Ultra-Dense 4-bit Importance Quantization (Extra Small) — aggressive quantization reducing model size while preserving quality |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents to an LLM before generation |
| **Qdrant** | Open-source vector database used for storing and querying embeddings |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and GPU programming model |
| **nvgpu** | NVIDIA GPU kernel driver — the accelerator driver on Jetson platforms |
| **nvpmodel** | NVIDIA power management tool — selects predefined power/clock profiles on Jetson |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum for sustained performance |
| **MAXN** | Maximum Performance power mode (mode 0) on Jetson — all cores active at full frequency |
| **systemd** | Init system and service manager

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:17 AM EST.*
