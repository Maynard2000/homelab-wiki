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

### Services

Three systemd-managed services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

The **llama-server** is the primary inference endpoint, currently loaded with `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. It binds to `0.0.0.0:8080` and serves the OpenAI-compatible API used by downstream tooling.

The **raphael-rag** service on port 8002 provides the retrieval-augmented generation API, backed by the **Qdrant** vector database on port 6333. Together they form the knowledge-retrieval layer that feeds context into inference calls.

### Model Configuration

The `tune-agx-architect.yml` playbook defines the llama-server runtime parameters:

| Parameter | Value |
|---|---|
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Context size | 65,536 tokens |
| Bind | `0.0.0.0:8080` |
| Service user | `maynard` |

### Power & Performance Tuning

The node runs at **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

Both are applied during baseline setup and reinforced in the tune playbook. A dedicated `jetson-clocks.service` ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Baseline Setup (`setup-agx-orin.yml`)

The Ansible playbook `setup-agx-orin.yml` provisions the node from a clean state:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
2. **Network configuration** — Ethernet interface `eno1` set to DHCP via NetworkManager (`Wired connection 1`), with a reload step if settings change.
3. **System packages** — installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
4. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
5. **Power mode** — sets `nvpmodel -m 0` (MAXN) and deploys `jetson-clocks.service` to lock clocks on boot.
6. **Docker** — ensures the Docker daemon is started and enabled.

### Architect Tuning (`tune-agx-architect.yml`)

The `tune-agx-architect.yml` playbook reconfigures llama-server for the Architect role:

1. Re-applies `nvpmodel -m 0` and `jetson_clocks` (idempotent).
2. Deploys the `llama-server.service` systemd unit with the Qwen4-35B model path, 65,536 context size, and `0.0.0.0:8080` binding.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference API |
| 8002 | raphael-rag | RAG retrieval API |
| 6333 | qdrant | Vector DB |

### Drift Detection

`profile_infra.yaml` compares **defined** (operator intent) against **detected** (machine-observed) state. All three services match on port and running state. The loaded model on port 8080 is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. Drift is **none**.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single die. |
| **GGUF** | A binary file format for storing quantized large language models, used by llama.cpp. |
| **UD-IQ4_XS** | A quantization scheme (Unsloth Dynamic 4-bit, Extra Small) that compresses model weights to ~4 bits per parameter, reducing memory usage with minimal quality loss. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents (retrieved from a vector store) into an LLM's context to improve factual accuracy. |
| **Qdrant** | An open-source vector similarity search engine used to store and query document embeddings for RAG. |
| **nvpmodel** | NVIDIA's power-model management CLI on Jetson devices; mode 0 = MAXN (maximum performance). |
| **jetson_clocks** | A Jetson utility that locks CPU, GPU, and EMC (external memory controller) clocks to their maximum supported frequencies. |
| **Drift** |

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:21 PM EST.*
