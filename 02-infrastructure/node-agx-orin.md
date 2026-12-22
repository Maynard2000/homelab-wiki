# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves the homelab as the **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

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

### Services

Three systemd services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

The **llama-server** is the primary inference endpoint. It serves the **Qwen4-35B-A3B-UD-IQ4_XS** model (shard 00001-of-00002) from `/opt/models/UD-IQ4_XS/` using the binary at `/opt/llama.cpp/build/bin/llama-server`. The service binds to `0.0.0.0:8080` with a context size of **65,536 tokens**, making it accessible across the network for deep-reasoning requests.

**Qdrant** on port 6333 provides the vector database for the RAG pipeline, while **raphael-rag** on port 8002 exposes the retrieval-augmented generation API that feeds context to the inference layer.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU cores and GPU at full clock).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking during inference.

These commands run both during tuning and at boot via a dedicated `jetson-clocks.service` (oneshot unit, `After=multi-user.target`).

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- **Passwordless sudo** for the `maynard` user via `/etc/sudoers.d/maynard`.
- **Ethernet** configured on `eno1` with DHCP (connection name: "Wired connection 1"), relying on Pi-hole DHCP reservation for a stable IP.
- **CUDA environment** exported via `/etc/profile.d/cuda.sh`, adding `/usr/local/cuda/bin` to `PATH` and `/usr/local/cuda/lib64` to `LD_LIBRARY_PATH`.
- **Baseline packages** installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
- **[Docker](/glossary#docker)** enabled and started.

---

## Deployment & Wiring

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference (Qwen4-35B) |
| 8002 | raphael-rag | RAG API endpoint |
| 6333 | qdrant | Vector DB queries |

### Systemd Units

| Unit | Type | Role |
|---|---|---|
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector store |
| `raphael-rag.service` | long-running | RAG API |
| `jetson-clocks.service` | oneshot | Boot-time clock lock |

The `llama-server.service` unit is deployed by `tune-agx-architect.yml` and runs as user `maynard`. It starts after `network.target` and launches the llama.cpp CUDA binary with the Architect-role model path and 65K context.

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (sudo, network, CUDA, packages) |
| `tune-agx-architect.yml` | Power tuning + llama-server unit deployment |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation). The tuning playbook is re-runnable — it overwrites the systemd unit file each time, ensuring the inference config stays in sync with the declared intent in `profile_infra.yaml`.

### Drift Detection

`profile_infra.yaml` compares **defined** (operator intent) against **detected** (machine-observed) state. For `agx-orin`, all three services match on name, port, and running state. The loaded model on port 8080 is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. Drift is reported as `none`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all core computing components integrated onto a single circuit board. |
| **GPU** | Graphics Processing Unit — a processor optimized for parallel math, used here for AI inference acceleration. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and API for general-purpose GPU computing. |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized large language models, used by llama.cpp. |
| **UD-IQ4_XS** | Ultra-Dense 4-bit quantization with extra-small block size — a compression scheme that reduces model memory usage with minimal quality loss. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents (retrieved from a vector store) into an LLM's context to improve answer accuracy. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **API** | Application Programming Interface — a set of endpoints that allow programs to communicate over a network. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:55 PM EST.*
