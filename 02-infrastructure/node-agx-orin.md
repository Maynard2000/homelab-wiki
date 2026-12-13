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

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | qdrant.service | running |
| raphael-rag | 8002 | raphael-rag.service | running |
| llama-server | 8080 | llama-server.service | running |

The **llama-server** instance is loaded with model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, served from `/opt/models/UD-IQ4_XS/`. It binds to `0.0.0.0:8080` with a context window of **65 536 tokens**, making it the homelab's primary deep-reasoning endpoint.

A future **vision-model** service is planned (state: on-demand) but not yet deployed.

### Network Configuration

The node uses a static IP assignment managed via NetworkManager:

| Setting | Value |
|---|---|
| Static IP | 192.168.1.128/24 |
| Gateway | 192.168.1.1 |
| DNS servers | 192.168.1.2, 1.1.1.1 |
| Interface | eno1 ("Wired connection 1") |

### Power & Performance Tuning

The Jetson is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated `jetson-clocks.service` ensures clocks are re-applied on every boot. The `tune-agx-architect.yml` playbook also enforces this at the start of each tuning run.

### User & Access

The service user is `maynard`, configured with passwordless sudo via `/etc/sudoers.d/maynard`.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node setup:

- Configures passwordless sudo for `maynard`
- Sets static IPv4 on `eno1` via `community.general.nmcli`
- Updates apt cache and applies safe upgrades
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment variables in `/etc/profile.d/cuda.sh` (PATH + LD_LIBRARY_PATH)
- Sets Jetson power mode to MAXN
- Creates and enables `jetson-clocks.service` for boot-time clock locking
- Ensures Docker is started and enabled

**2. `tune-agx-architect.yml` — Architect Role Tuning**

This playbook configures the llama-server for its deep-strategist role:

- Enforces MAXN power mode and locked clocks
- Deploys the `llama-server.service` systemd unit with the Architect model configuration
- Sets binary path: `/opt/llama.cpp/build/bin/llama-server`
- Sets model path: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- Binds to `0.0.0.0:8080` with 65536 context size

### Systemd Units

| Unit | Purpose |
|---|---|
| jetson-clocks.service | Oneshot; locks clocks at boot |
| llama-server.service | CUDA inference server (Architect) |
| qdrant.service | Vector database |
| raphael-rag.service | RAG API layer |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector store) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

### Drift Status

The node reports **zero drift** — defined roles, detected roles, and running services all align. The loaded model on `:8080` matches the expected Qwen4-35B-A3B GGUF file.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance Jetson module targeting edge AI workloads with unified memory architecture |
| **aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **GGUF** | A model file format optimized for llama.cpp inference; supports quantized weights |
| **IQ4_XS** | A quantization scheme (importance-matrix 4-bit extra-small) reducing model size while preserving quality |
| **MAXN** | Maximum Performance mode on Jetson devices; unlocks all CPU/GPU cores at highest clocks |
| **nvpmodel** | NVIDIA command-line tool to switch Jetson power modes |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to maximum for consistent performance |
| **RAG** | Retrieval-Augmented Generation; a technique combining LLM inference with external knowledge retrieval |
| **Qdrant** | An open-source vector database used for storing and querying embeddings |
| **llama-server** | The HTTP server binary from llama.cpp that serves GGUF models via an OpenAI-compatible API |
| **nvgpu** | NVIDIA GPU driver/kernel module for Jetson platforms |
| **systemd** | The init system and service manager on Linux; manages unit files for

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:26 AM EST.*
