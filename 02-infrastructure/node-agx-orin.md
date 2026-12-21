# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works)** pipeline — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag [API](/glossary#api) — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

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

Three systemd services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | llama-server.service | running |
| raphael-rag | 8002 | raphael-rag.service | running |
| qdrant | 6333 | qdrant.service | running |

The **llama-server** on port 8080 is the inference engine. It currently has `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` loaded — a 35-billion-parameter Qwen4 model in UD-IQ4_XS quantization, split across two GGUF shards. The **raphael-rag** service on port 8002 provides the retrieval-augmented generation API, backed by **Qdrant** on port 6333 as the vector database.

### Inference Model Details

The `tune-agx-architect.yml` playbook defines the llama-server configuration:

| Setting | Value |
|---|---|
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

The 65K context window is critical — it allows the model to hold large codebases, long conversation histories, and multi-document reasoning chains without truncation.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU cores and GPU at maximum frequency)
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking during inference

These are applied both during tuning and at boot via a dedicated `jetson-clocks.service` oneshot unit created by the baseline setup playbook.

---

## Deployment & Wiring

### Baseline Setup (`setup-agx-orin.yml`)

The Ansible playbook `setup-agx-orin.yml` provisions the node from scratch:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Network** — configures "Wired connection 1" on interface `eno1` via DHCP (nmcli), intended for Pi-hole DHCP reservation
3. **Packages** — installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
4. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
5. **Power mode** — sets `nvpmodel -m 0` (MAXN) and creates `jetson-clocks.service` to lock clocks at boot
6. **Docker** — ensures Docker daemon is started and enabled

### Architect Tuning (`tune-agx-architect.yml`)

The `tune-agx-architect.yml` playbook reconfigures llama-server for the Architect role:

1. Re-applies MAXN power mode and `jetson_clocks`
2. Deploys a systemd unit at `/etc/systemd/system/llama-server.service` with description "llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference (Qwen4-35B) |
| 8002 | raphael-rag | RAG API endpoint |
| 6333 | qdrant | Vector DB (HTTP/gRPC) |

### Drift Detection

`profile_infra.yaml` continuously compares **defined** (operator intent) against **detected** (machine-observed) state. All three services match — no drift. A future `vision-model` service is planned but excluded from drift calculations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules (Advanced GPU eXperience) |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **DHCP** | Dynamic Host Configuration Protocol — network protocol that automatically assigns IP addresses to devices |
| **GGUF** | GPT-Generated Unified Format — a binary file format for storing quantized language models, used by llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference acceleration |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and reason about language |
| **MAXN** | Maximum Performance power mode on Jetson devices — unlocks all CPU/GPU cores at full clock speed |
| **nGPU** | NVIDIA GPU — the kernel-level driver interface for NVIDIA graphics hardware on Tegra/Jetson platforms |
| **nmcli** | Network Manager Command Line Interface — tool for managing network connections on Linux |
| **Qdrant** | An open-source vector similarity search engine used to store and query embeddings for RAG |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents (retrieved from a vector DB) into an LLM's context to improve factual accuracy |
| **SoC** | System on a Chip — an integrated

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:59 AM EST.*
