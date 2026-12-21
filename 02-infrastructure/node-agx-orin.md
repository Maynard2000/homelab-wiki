# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — **Qdrant** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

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
| Detected (live) | *(none — node unreachable)* |
| Future (planned) | vision-inference, ml-offload |

---

## Configuration & Components

### Services

Three systemd services are defined and enabled on the node:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| qdrant | 6333 | `qdrant.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD via inventory).

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split across two GGUF shards. The model file resides at:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binds to `0.0.0.0:8080` with a **65,536-token context window**, making it suitable for deep multi-step reasoning and architectural analysis tasks.

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0 via `nvpmodel`) with **locked clocks** (`jetson_clocks`) to ensure maximum sustained GPU throughput. A dedicated `jetson-clocks.service` applies the clock lock at every boot via a oneshot systemd unit.

### Network Configuration

Ethernet interface `eno1` is configured via NetworkManager (`nmcli`) with DHCP (auto method), relying on a **Pi-hole DHCP reservation** for consistent IP assignment. The connection name is `Wired connection 1`.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | llama-server unit + model tuning |

**`setup-agx-orin.yml`** performs initial provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up Ethernet via `nmcli` for DHCP reservation
- Runs `apt update` + safe upgrades
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Writes `/etc/profile.d/cuda.sh` to export CUDA `PATH` and `LD_LIBRARY_PATH`
- Sets `nvpmodel -m 0` (MAXN) and creates `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** deploys the inference workload:

- Applies MAXN power mode and `jetson_clocks` at runtime
- Writes the `llama-server.service` systemd unit to `/etc/systemd/system/`
- Configures the binary at `/opt/llama.cpp/build/bin/llama-server`
- Sets bind address `0.0.0.0:8080`, context size 65536

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector DB) | HTTP |

### Key Paths

| Path | Purpose |
|---|---|
| `/opt/llama.cpp/build/bin/llama-server` | Inference binary |
| `/opt/models/UD-IQ4_XS/` | Model shard directory |
| `/etc/systemd/system/llama-server.service` | Inference unit file |
| `/etc/systemd/system/jetson-clocks.service` | Clock lock unit |
| `/etc/profile.d/cuda.sh` | CUDA environment |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's Automotive/General-compute eXpert platform line — the Jetson AGX Orin is the high-end developer kit in that family. |
| **SoC** | System on a Chip — a complete computer (CPU, GPU, memory controller, I/O) integrated onto a single chip. |
| **aarch64** | The 64-bit ARM instruction set architecture, used by the Jetson's processor. |
| **nvgpu** | NVIDIA's kernel-mode GPU driver interface for Jetson/embedded devices. |
| **GGUF** | A binary file format for storing quantized large language models, designed for efficient loading with llama.cpp. |
| **UD-IQ4_XS** | A specific quantization scheme (Ultra-Dense 4-bit Extra Small) that compresses model weights to ~4 bits per parameter, reducing memory usage at minimal quality loss. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector store before generating a response, grounding outputs in factual data. |
| **Qdrant** | An open-source vector similarity search engine used to store and query document embeddings for RAG. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and programming model for GPU acceleration. |
| **MAXN** | The maximum-performance power mode on Jetson devices, unlocking all CPU/GPU cores at full clock speeds. |
| **jetson_clocks** | A Jetson utility that locks CPU, GPU, and memory clocks to their maximum supported frequencies for consistent peak performance. |
| **nvpmodel** | NVIDIA's power-model management tool on Jetson — selects predefined power/performance profiles (mode 0 = MAXN). |
| **systemd** | The init system and service manager on Linux —

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:09 PM EST.*
