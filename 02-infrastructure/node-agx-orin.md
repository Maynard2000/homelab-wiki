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

| Service | Port | Unit file | State |
|---|---|---|---|
| Qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter model quantized to 4-bit with UD (Unsloth Dynamic) IQ4_XS compression, split across two GGUF shards. The model path is `/opt/models/UD-IQ4_XS/`, and the binary lives at `/opt/llama.cpp/build/bin/llama-server`. Context window is set to **65,536 tokens**, bound to `0.0.0.0:8080` for network-wide access.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at max frequency).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, eliminating dynamic scaling jitter during inference.

These are applied both at boot (via a dedicated `jetson-clocks.service` oneshot unit) and re-applied whenever the tuning playbook runs.

---

## Deployment & Wiring

### Baseline Setup (`setup-agx-orin.yml`)

The initial provisioning playbook configures the node from a fresh JetPack install:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
2. **Ethernet** — configures `Wired connection 1` on interface `eno1` with DHCP (method4: auto), relying on Pi-hole DHCP reservation for a stable IP.
3. **Package installs** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
4. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
5. **Power mode** — sets `nvpmodel -m 0` (MAXN) and creates `jetson-clocks.service` to lock clocks at boot.
6. **Docker** — ensures the Docker daemon is started and enabled.

### Architect Tuning (`tune-agx-architect.yml`)

This playbook deploys the production `llama-server.service` unit file to `/etc/systemd/system/llama-server.service`. The unit is configured as a long-running service that starts after `network.target`, runs as user `maynard`, and invokes `llama-server` with the Qwen4-35B model at 65K context on port 8080.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units Summary

| Unit | Type | Purpose |
|---|---|---|
| `jetson-clocks.service` | oneshot | Lock clocks at boot |
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector database |
| `raphael-rag.service` | long-running | RAG API backend |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **GGUF** | A binary file format for storing large language models optimized for CPU/GPU inference with llama.cpp. |
| **UD-IQ4_XS** | Unsloth Dynamic 4-bit quantization at extra-small block size — compresses a model to ~4 bits per weight while preserving quality. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents from a vector store into an LLM's context to ground responses in factual data. |
| **Qdrant** | An open-source vector database optimized for fast similarity search over high-dimensional embeddings. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **nvpmodel** | NVIDIA's Jetson power-mode utility; mode 0 = MAXN (maximum performance, all cores active). |
| **jetson_clocks** | A Jetson utility that locks CPU, GPU, and EMC (memory controller) clocks to their maximum frequencies. |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single die. |
| **aarch64** | The 64-bit ARM architecture (also called ARMv8-A or ARM64). |
| **nvgpu** | NVIDIA's kernel-mode GPU driver for Tegra/SoC platforms (Jetson family). |
| **Drift** | A mismatch between *defined* intent (what the operator wants) and *detected* reality (what discovery finds on the machine). |
| **Tier-2 deep strategist** | The homelab's role for a node handling complex, multi-step reasoning tasks with large models, as opposed to fast tactical code generation (tier-1). |
| **oneshot** | A systemd service type that runs once to completion rather than staying resident. |
| **DHCP reservation** | A router/DHCP-server

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:00 AM EST.*
