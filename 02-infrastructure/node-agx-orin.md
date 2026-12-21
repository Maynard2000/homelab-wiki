# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works)** pipeline — **Qdrant** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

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

### Services

Three systemd services are defined and currently detected as running with zero drift:

| Service | Port | Unit File | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

A future **vision-model** service is planned (on-demand, port TBD) to support the vision-inference role.

### Active Model

The `llama-server` instance is loaded with:

```
:8080 -> Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35B-parameter Qwen4 model using UD-IQ4_XS quantization split across two GGUF shards. The model path on disk is `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **[nvpmodel](/glossary#nvpmodel) -m 0** — sets MAXN power mode (all CPU/GPU cores active)
- **[jetson_clocks](/glossary#jetson-clocks)** — locks CPU, [GPU](/glossary#gpu), and memory clocks to maximum frequency

These are applied both at boot (via a dedicated `jetson-clocks.service`) and re-applied during tuning runs.

---

## Deployment & Wiring

### Network Configuration

The baseline setup (`setup-agx-orin.yml`) configures:

- **Interface:** `eno1` with NetworkManager connection "Wired connection 1"
- **Method:** [DHCP](/glossary#dhcp) (auto) with a Pi-hole DHCP reservation ensuring a stable IP
- **Passwordless sudo** for user `maynard`

### CUDA Environment

CUDA paths are set globally via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

### systemd Units

| Unit | Purpose | Type |
|---|---|---|
| `jetson-clocks.service` | Lock clocks at boot | oneshot |
| `llama-server.service` | CUDA inference (Architect) | long-running |
| `qdrant.service` | Vector database | long-running |
| `raphael-rag.service` | RAG API server | long-running |

The `llama-server` unit binds to `0.0.0.0:8080` with a context size of 65,536 tokens, running as user `maynard` with the binary at `/opt/llama.cpp/build/bin/llama-server`.

### Ansible Playbooks

| Playbook | Role |
|---|---|
| `setup-agx-orin.yml` | Baseline: network, sudo, packages, CUDA, power |
| `tune-agx-architect.yml` | Performance: MAXN mode, llama-server unit deploy |

### Baseline Packages

Installed via apt: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`. Docker is enabled and started as a service.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's "Automotive-grade eXcellence" product line — high-performance embedded computing modules |
| **SoC** | System on a Chip — all core computing components integrated onto a single chip |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for quantized LLMs |
| **UD-IQ4_XS** | "Ultra-Dense Improved Quantization, 4-bit eXtra Small" — a quantization scheme reducing model size while preserving quality |
| **RAG** | Retrieval-Augmented Generation — combining LLM inference with a vector-search knowledge base |
| **Qdrant** | An open-source vector similarity search engine used as the RAG backend |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and GPU API |
| **nvpmodel** | NVIDIA power-model utility — selects predefined power/performance profiles on Jetson devices |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum for consistent peak performance |
| **MAXN** | Maximum Power Mode (mode 0) — enables all available CPU and GPU cores at full clock speed |
| **Drift** | Discrepancy between defined intent (what should be running) and detected reality (what is actually running) |
| **Tier-2 Deep Strategist** | Role designation for the node handling complex, multi-step reasoning tasks (as opposed to fast tactical responses) |
| **Edge AI Worker** | Role for performing AI inference at the network edge rather than in a data center |
| **aarch64** | 64-bit ARM architecture — the instruction set used by the Jetson's processor |
| **nvgpu** | NVIDIA GPU kernel driver — provides GPU acceleration on Jetson platforms |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks like clock locking) |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:15 AM EST.*
