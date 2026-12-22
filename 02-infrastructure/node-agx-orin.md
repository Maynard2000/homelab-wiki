# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves the homelab as the **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag [API](/glossary#api) — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

The **llama-server** is the inference engine, currently loaded with `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. It binds to `0.0.0.0:8080` and serves the OpenAI-compatible API. The **raphael-rag** service on port 8002 provides the retrieval-augmented generation API, backed by **Qdrant** on port 6333 for vector similarity search.

### Model Configuration

The `tune-agx-architect.yml` playbook defines the llama-server deployment parameters:

| Parameter | Value |
|---|---|
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind host | `0.0.0.0` |
| Bind port | `8080` |
| Context size | `65536` tokens |
| Service user | `maynard` |

The model uses **[UD-IQ4_XS](/glossary#ud-iq4-xs)** quantization — an ultra-dense 4-bit format that compresses the 35B-parameter Qwen4 model into two [GGUF](/glossary#gguf) shards while preserving reasoning quality. The 65,536-token context window enables deep multi-step reasoning chains that the tier-1 node's smaller model cannot sustain.

### Power & Performance Tuning

The node runs at maximum performance through two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU, GPU, and memory frequencies to their maximum values, preventing dynamic downclocking.

Both are applied during baseline setup and reinforced in the tune playbook. A dedicated `jetson-clocks.service` ensures clocks are locked on every boot.

---

## Deployment & Wiring

### Baseline Setup (`setup-agx-orin.yml`)

The Ansible playbook `setup-agx-orin.yml` provisions the node from a clean state:

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for user `maynard` |
| Network | Static DHCP reservation via `nmcli` on `eno1` |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA paths | `/etc/profile.d/cuda.sh` sets PATH and LD_LIBRARY_PATH |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot, enabled) |
| Docker | Started and enabled |

The network configuration uses `community.general.nmcli` to set up "Wired connection 1" on interface `eno1` with DHCP, allowing Pi-hole to assign a consistent IP reservation.

### Architect Tuning (`tune-agx-architect.yml`)

The `tune-agx-architect.yml` playbook deploys the production llama-server configuration:

1. Ensures MAXN power mode and locked clocks are active.
2. Writes the systemd unit to `/etc/systemd/system/llama-server.service` with the full model path, context size, and network binding.
3. The unit description reads: *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"*.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (inference API) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector store) | HTTP/gRPC |

### Systemd Units

All three services are managed as systemd units with `enabled: true`, ensuring they start on boot. The `jetson-clocks.service` is a oneshot unit that runs at `multi-user.target` with `RemainAfterExit=yes`, guaranteeing maximum performance from the moment the node is available.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance Jetson module targeting edge AI and robotics workloads with integrated GPU acceleration. |
| **aarch64** | 64-bit ARM architecture; the instruction set used by the Jetson AGX Orin's CPU. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **Docker** | Container runtime that packages applications with their dependencies into portable, isolated containers. |
| **GGUF** | A binary file format for storing model weights optimized for llama.cpp inference. |
| **MAXN** | Maximum Performance mode (mode 0) on Jetson devices — unlocks all CPU/GPU clocks. |
| **nvpmodel** | NVIDIA command-line tool to switch between power modes on Jetson hardware. |
| **Qdrant** | An open-source vector similarity search engine used for storing and querying embeddings. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents into an LLM's context to improve factual accuracy. |
| **SoC** | System on a Chip — an integrated

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:23 PM EST.*
