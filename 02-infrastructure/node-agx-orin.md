# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag [API](/glossary#api) — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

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

The loaded model on port 8080 is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` — a 35-billion-parameter Mixture-of-Experts model with only 3B active parameters per token, quantized to UD-IQ4_XS format and split across two GGUF shards.

### Power & Clock Configuration

The node is locked to maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum performance), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks at their maximum supported frequencies, preventing dynamic downclocking.

A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures `jetson_clocks` runs on every boot, with `RemainAfterExit=yes` so the unit stays in an active state.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** configured on `eno1` with DHCP (connection name: "Wired connection 1"), managed through NetworkManager (`nmcli`)
- **CUDA environment** exported via `/etc/profile.d/cuda.sh`, adding `/usr/local/cuda/bin` to `PATH` and `/usr/local/cuda/lib64` to `LD_LIBRARY_PATH`
- **Baseline packages**: curl, git, htop, tmux, cmake, build-essential, python3-venv
- **[Docker](/glossary#docker)** started and enabled

---

## Deployment & Wiring

### llama-server Systemd Unit

The `tune-agx-architect.yml` playbook deploys the inference server unit. Key parameters:

| Parameter | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

The unit description reads: *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"*. It starts after `network.target` and runs as a persistent service.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference API (OpenAI-compatible) |
| 8002 | raphael-rag | RAG retrieval API |
| 6333 | qdrant | Vector database |

### Playbook Execution Order

1. **`setup-agx-orin.yml`** — baseline provisioning (network, packages, CUDA, power, Docker)
2. **`tune-agx-architect.yml`** — role-specific tuning (power lock, llama-server unit deployment with model and context configuration)

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation). The tune playbook re-applies `nvpmodel` and `jetson_clocks` idempotently before deploying the updated systemd unit, ensuring clocks are locked even if the node rebooted without the oneshot service.

### Drift Detection

The `profile_infra.yaml` infrastructure profile tracks three states per service: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned, excluded from drift calculations). Currently all three services match between defined and detected states, yielding `drift: none`. A future `vision-model` service is declared with `state: on-demand` but excluded from drift scoring.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC (System on Chip) module targeting edge AI and robotics workloads |
| **aarch64** | 64-bit ARM architecture; the instruction set used by the Jetson's CPU |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for storing quantized weights |
| **UD-IQ4_XS** | A quantization scheme (Unsloth Dynamic 4-bit, Extra Small) that compresses model weights to ~4 bits per parameter while preserving quality |
| **MoE** | Mixture of Experts — an architecture where only a subset of model parameters ("experts") activate per token, enabling large total size with low per-token compute |
| **RAG** | Retrieval-Augmented Generation — a pattern where an LLM queries a vector database for relevant context before generating a response |
| **Qdrant** | An open-source vector similarity search engine used as the RAG knowledge store |
| **nvpmodel** | NVIDIA's Jetson power-mode management tool; mode 0 = MAXN (maximum performance) |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks at maximum frequency for consistent peak performance |
| **systemd** | The init system and service manager on Linux; manages

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:43 PM EST.*
