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
| Detected (live) | *(none — node unreachable)* |
| Future (planned) | vision-inference, ml-offload |

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time, so detected roles and services are empty. The defined intent remains authoritative.

---

## Configuration & Components

### Services

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port/unit TBD).

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

Model path on disk: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook locks the Jetson to maximum performance:

- **`nvpmodel -m 0`** — sets MAXN power mode (all CPU/GPU cores active)
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies

These are applied both at provisioning time and via a dedicated `jetson-clocks.service` oneshot unit that re-applies them on every boot.

---

## Deployment & Wiring

### Baseline Setup (`setup-agx-orin.yml`)

The provisioning playbook performs these steps in order:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Network config** — sets `Wired connection 1` (interface `eno1`) to DHCP auto, relying on Pi-hole DHCP reservation for a stable IP
3. **System updates** — `apt update` + safe upgrades
4. **Baseline packages** — installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
5. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
6. **Power mode** — `nvpmodel -m 0` (MAXN)
7. **Clock lock service** — deploys `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`, `WantedBy=multi-user.target`)
8. **Docker** — ensures `docker` service is started and enabled

### Architect Tuning (`tune-agx-architect.yml`)

This playbook reconfigures `llama-server` specifically for the Architect role:

| Variable | Value |
|---|---|
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |
| `service_user` | `maynard` |

It deploys a systemd unit at `/etc/systemd/system/llama-server.service` with `After=network.target`, then re-applies MAXN power mode and locked clocks before starting.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (OpenAI-compat) |

### Systemd Units Summary

| Unit | Type | Trigger |
|---|---|---|
| `qdrant.service` | standard | enabled at boot |
| `raphael-rag.service` | standard | enabled at boot |
| `llama-server.service` | standard | enabled at boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU driver/kernel module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents to an LLM before generating a response |
| **LLM** | Large Language Model — AI model trained on massive text corpora to generate and reason about language |
| **GGUF** | File format used by llama.cpp to store quantized model weights |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that compresses model weights to reduce memory usage |
| **ctx_size** | Context size — maximum number of tokens the model can "see" at once (65 536 here) |
| **MAXN** | Maximum Performance power mode on Jetson — activates all CPU/GPU cores at full clock |
| **nvpmodel** | NVIDIA command-line tool to switch Jetson power modes |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum for consistent performance |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **systemd** | Init system and service manager on Linux — handles boot, service lifecycle, and dependencies |
| **oneshot** | A systemd service type for tasks that run once and exit (e.g., clock locking) |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:41 AM EST.*
