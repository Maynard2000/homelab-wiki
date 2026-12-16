# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65,536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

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

| Service | Port | Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### Loaded Model

The `llama-server` instance runs:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35B-parameter Mixture-of-Experts model (Qwen4-35B-A3B) quantised to UD-IQ4_XS format, split across two GGUF shards. The model is served at **65,536-token context** via the `tune-agx-architect.yml` playbook.

### Key Configuration Details

From the `tune-agx-architect.yml` playbook:

- **Service user:** `maynard`
- **Binary path:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind address:** `0.0.0.0:8080`
- **Context size:** 65,536 tokens
- **Power mode:** MAXN (mode 0) with locked clocks via `jetson_clocks`

---

## Deployment & Wiring

### Baseline Setup (`setup-agx-orin.yml`)

The Ansible playbook `setup-agx-orin.yml` provisions the node from scratch:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Network:** Configures `Wired connection 1` on interface `eno1` with DHCP (auto), relying on Pi-hole DHCP reservation for a stable IP
3. **System packages:** `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
4. **CUDA environment:** Sets `PATH` and `LD_LIBRARY_PATH` via `/etc/profile.d/cuda.sh`
5. **Power tuning:** Sets `nvpmodel -m 0` (MAXN mode) and creates a `jetson-clocks.service` systemd unit to lock clocks at maximum on every boot
6. **Docker:** Ensures Docker daemon is started and enabled

### Performance Locking

Two mechanisms ensure sustained peak performance:

| Mechanism | Method | Persistence |
|---|---|---|
| `nvpmodel -m 0` | Sets MAXN power mode | Applied at setup time |
| `jetson_clocks` | Locks CPU/GPU clocks to max | `jetson-clocks.service` on boot |

The `tune-agx-architect.yml` playbook re-applies both before deploying the updated `llama-server` systemd unit, ensuring the inference server always starts under maximum performance conditions.

### systemd Unit: `llama-server.service`

Deployed by `tune-agx-architect.yml` to `/etc/systemd/system/llama-server.service`:

- **Description:** llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
- **Ordering:** `After=network.target`
- **ExecStart:** `/opt/llama.cpp/build/bin/llama-server` with model path, bind `0.0.0.0:8080`, context 65536

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP/gRPC |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

### Playbook Execution Order

1. `setup-agx-orin.yml` — baseline provisioning (network, packages, CUDA, power, Docker)
2. `tune-agx-architect.yml` — role-specific tuning (power lock, llama-server unit deployment)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson modules (Advanced GPU eXperience) |
| **SoC** | System on a Chip — all computing components integrated onto a single circuit |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents into an LLM prompt to ground responses in factual data |
| **GGUF** | GPT-Generated Unified Format — the standard file format for llama.cpp models |
| **UD-IQ4_XS** | A quantisation scheme (Ultra-Dense 4-bit eXtreme Small) that compresses model weights to ~4 bits per parameter, reducing memory usage at minimal quality loss |
| **MoE** | Mixture of Experts — an architecture where only a subset of model parameters ("experts") activate per token, giving large capacity with lower compute cost |
| **MAXN** | Maximum Performance power mode on Jetson devices — unlocks all CPU/GPU cores at full clock speed |
| **nvpmodel** | NVIDIA's command-line tool for switching Jetson power modes |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to their maximum frequencies for deterministic performance |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **nvgpu** | NVIDIA GPU kernel driver used

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:56 AM EST.*
