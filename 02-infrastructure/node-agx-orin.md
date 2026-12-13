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
| llama-server | 8080 | llama-server.service | running |
| raphael-rag | 8002 | raphael-rag.service | running |
| qdrant | 6333 | qdrant.service | running |

The **llama-server** instance is loaded with `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, a quantized GGUF model split across two shards. It binds to `0.0.0.0:8080` and serves as the primary inference endpoint for deep-reasoning queries.

**Qdrant** provides the vector database backend on port 6333, while **raphael-rag** (port 8002) acts as the retrieval-augmented generation API layer that queries Qdrant and feeds context into the LLM pipeline.

### Model Details

| Property | Value |
|---|---|
| Model | Qwen4-35B-A3B |
| Quantization | UD-IQ4_XS |
| Shards | 2 (00001-of-00002) |
| Context size | 65 536 tokens |
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/` |

### Power & Performance Tuning

The node runs in **MAXN power mode** (mode 0) with locked CPU/GPU clocks via `jetson_clocks`. This ensures maximum sustained performance for inference workloads — critical when serving a 35B-parameter model on ARM hardware.

---

## Deployment & Wiring

### Network Configuration

The node is configured with a static IP via NetworkManager (`nmcli`):

| Setting | Value |
|---|---|
| Static IP | `192.168.1.128/24` |
| Gateway | `192.168.1.1` |
| DNS | `192.168.1.2`, `1.1.1.1` |
| Interface | `eno1` (Wired connection 1) |

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml`** — Baseline provisioning:
- Configures passwordless sudo for user `maynard`
- Sets static IP via `community.general.nmcli`
- Updates apt cache and applies safe upgrades
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA PATH and `LD_LIBRARY_PATH` in `/etc/profile.d/cuda.sh`
- Sets Jetson power mode to MAXN (`nvpmodel -m 0`)
- Creates `jetson-clocks.service` (oneshot, locks clocks at boot)
- Ensures Docker is started and enabled

**2. `tune-agx-architect.yml`** — Role-specific tuning:
- Re-applies MAXN power mode and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit configured for the Architect role
- Sets bind address to `0.0.0.0:8080`
- Configures context size to 65 536 tokens
- Points to the Qwen4-35B-A3B model path

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `jetson-clocks.service` | oneshot | Lock clocks at max on boot |
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector DB |
| `raphael-rag.service` | long-running | RAG API layer |

### Drift Status

The node reports **zero drift** — defined roles, detected roles, and running services all match. The only pending addition is a future `vision-model` service (on-demand state), which has not yet been deployed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ARM64 / aarch64** | A 64-bit processor architecture used in mobile devices, embedded systems, and servers. Contrasts with x86_64 (Intel/AMD desktop). |
| **SoC** | System on a Chip — all core computing components (CPU, GPU, memory controller) integrated onto a single chip. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **GGUF** | GPT-Generated Unified Format — a binary file format for storing quantized large language models, used by llama.cpp. |
| **Quantization (UD-IQ4_XS)** | Reducing model weight precision from 16-bit to ~4-bit to save memory. "UD" = Unsloth Dynamic, "IQ4_XS" = importance-matrix quantization at extra-small size. |
| **Context size** | Maximum number of tokens (word fragments) the model can consider in a single prompt + response window. 65 536 tokens ≈ ~50 000 words. |
| **RAG** | Retrieval-Augmented Generation — a technique where the LLM is given relevant documents retrieved from a vector database before answering, reducing hallucination. |
| **Vector DB (Qdrant)** | A database optimized for storing and searching high-dimensional embeddings (numerical representations of text meaning). Qdrant is the specific engine used here. |
| **nvgpu** | NVIDIA GPU driver module for Tegra/Jetson platforms — the kernel-level interface between the

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:21 AM EST.*
