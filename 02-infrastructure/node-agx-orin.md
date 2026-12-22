# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves the homelab as the **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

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

Three systemd-managed services run on `agx-orin`, all confirmed active with zero drift:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

A future **vision-model** service is planned (on-demand, port/unit TBD in inventory).

### Active Model

The llama-server instance loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter Qwen4 model using UD-IQ4_XS quantization split across two GGUF shards. The model path is `/opt/models/UD-IQ4_XS/`, and the binary lives at `/opt/llama.cpp/build/bin/llama-server`. Context window is set to **65,536 tokens**, and the server binds to `0.0.0.0:8080` for network-wide access.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at maximum frequency).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking during inference.

These are applied both at boot (via a dedicated `jetson-clocks.service` oneshot unit) and re-asserted whenever the tuning playbook runs.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- Passwordless sudo for the `maynard` user
- Ethernet (`eno1`) configured via NetworkManager for DHCP reservation through Pi-hole
- CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) set in `/etc/profile.d/cuda.sh`
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- [Docker](/glossary#docker) service enabled and started

---

## Deployment & Wiring

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference API (OpenAI-compatible) |
| 8002 | raphael-rag | RAG knowledge-retrieval API |
| 6333 | qdrant | Vector database (embeddings store) |

### Systemd Units

| Unit | Role | Notes |
|---|---|---|
| `llama-server.service` | Inference engine | Deployed by `tune-agx-architect.yml` |
| `qdrant.service` | Vector store | Enabled, running |
| `raphael-rag.service` | RAG API | Enabled, running |
| `jetson-clocks.service` | Clock lock | Oneshot, `RemainAfterExit=yes` |

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, packages, CUDA, Docker) |
| `tune-agx-architect.yml` | Power tuning + llama-server unit deployment for Architect role |

### Drift Detection

The `profile_infra.yaml` infrastructure profile tracks defined vs. detected state. All three services are defined as `enabled` and detected as `running` — drift is `none`. The loaded model on port 8080 matches the expected Qwen4-35B-A3B GGUF shard, confirming the correct model is active.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC (System on Chip) module designed for edge AI and robotics workloads. |
| **aarch64** | The 64-bit ARM processor architecture — the instruction set used by the Jetson's CPU, as opposed to x86_64 used by typical desktops. |
| **SoC** | System on Chip — an entire computer (CPU, GPU, memory controller, I/O) integrated onto a single chip. |
| **GGUF** | A file format for storing quantized large language models, optimized for use with llama.cpp. |
| **UD-IQ4_XS** | A specific quantization scheme (Ultra-Dense 4-bit Extra Small) that compresses model weights to reduce memory usage while preserving quality. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before generating a response, grounding its answers in real data. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings used in RAG pipelines. |
| **CUDA** | NVIDIA's parallel computing platform and API that allows GPU-accelerated general-purpose computation. |
| **nvpmodel** | NVIDIA's power-mode management tool for Jetson devices — controls which CPU/GPU cores are active and their voltage/frequency caps. |
| **jetson_clocks** | A Jetson utility that locks all hardware clocks to their maximum values, eliminating dynamic frequency scaling for consistent performance. |
| **MAXN** | The highest power mode on Jetson devices (mode 0), enabling all processing cores at maximum clock speeds. |
| **systemd** | The init system and service manager on Linux — responsible for starting, stopping, and monitoring background services. |
| **oneshot** | A systemd service type for tasks that run once and exit (as opposed to long-running daemons). |
| **Drift** | The difference between declared intent (what you say should be running

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:00 PM EST.*
