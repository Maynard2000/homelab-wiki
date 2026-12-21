# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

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

### Services & Ports

Three systemd services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

A future **vision-model** service is planned (on-demand state) but not yet deployed.

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35B-parameter model in UD-IQ4_XS quantization split across two GGUF shards. Key parameters from the tuning playbook:

| Parameter | Value |
|---|---|
| Model path | `/opt/models/UD-IQ4_XS/` |
| Context size | 65,536 tokens |
| Bind address | `0.0.0.0:8080` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Service user | `maynard` |

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets MAXN power mode (all CPU/GPU cores active at highest clocks)
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to maximum frequency, preventing dynamic downclocking

This is also applied at boot via a dedicated `jetson-clocks.service` oneshot unit created by the baseline setup playbook.

### Baseline Setup

The `setup-agx-orin.yml` playbook configures the node from scratch:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) set to DHCP via NetworkManager (`Wired connection 1`) for Pi-hole IP reservation
- CUDA environment variables exported in `/etc/profile.d/cuda.sh`
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Docker service started and enabled

---

## Deployment & Wiring

### Systemd Units

| Unit file | Purpose |
|---|---|
| `llama-server.service` | CUDA inference server (Architect role) |
| `qdrant.service` | Vector database for RAG retrieval |
| `raphael-rag.service` | RAG API layer (port 8002) |
| `jetson-clocks.service` | Oneshot: locks clocks at boot |

The `llama-server.service` unit is deployed by `tune-agx-architect.yml` with `After=network.target` and runs as user `maynard`.

### Playbook Execution Order

1. **`setup-agx-orin.yml`** — baseline OS config, packages, CUDA paths, power mode, Docker
2. **`tune-agx-architect.yml`** — deploys the tuned `llama-server` unit with model path, context size, and bind settings

Both playbooks target `hosts: agx-orin` with `become: true` (root privileges).

### Network Exposure

The `llama-server` binds to `0.0.0.0:8080`, making it reachable from other homelab nodes. The tier-1 node (`maynard-Z170N-Gaming-5`) also runs its own `llama-server` on port 8080 with the smaller `qwen2.5-coder-7b` model for fast tactical inference.

### Drift Detection

`profile_infra.yaml` compares defined intent against detected reality. All three services (qdrant, raphael-rag, llama-server) are defined as `enabled` and detected as `running` — resulting in `drift: none`. The loaded model on port 8080 matches the expected Qwen4-35B-A3B GGUF shard.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **GGUF** | GPT-Generated Unified Format — file format for storing quantized LLM weights used by llama.cpp |
| **UD-IQ4_XS** | A specific quantization scheme (Ultra-Dense 4-bit eXtra Small) that compresses model weights to reduce memory usage |
| **RAG** | Retrieval-Augmented Generation — technique where an LLM fetches relevant documents from a vector store before generating a response |
| **Qdrant** | An open-source vector database optimized for similarity search, used here as the RAG backend |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and GPU programming model |
| **nvgpu** | NVIDIA GPU kernel driver module on ARM-based Jetson platforms |
| **MAXN** | Maximum Performance power mode on Jetson devices — activates all CPU/GPU cores at highest clock speeds |
| **nvpmodel** | NVIDIA command-line tool to switch between Jetson power modes |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and EMC clocks to their maximum frequencies |
| **systemd** | The init system and service manager on Linux — handles boot, service lifecycle, and dependencies |
| **oneshot** | A systemd service type that runs a single command and exits (used for boot-time tasks like clock locking) |
| **aarch64** | 64-bit ARM architecture — the instruction set used by the Jetson AGX Orin |
| **Drift** | Mismatch between defined intent (what should be running) and detected reality (what

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:59 PM EST.*
