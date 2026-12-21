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

### Services

Three systemd-managed services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

The loaded model on port 8080 is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.

### llama-server (Architect Role)

The `tune-agx-architect.yml` playbook configures `llama-server` for the Architect role with these key parameters:

| Parameter | Value |
|---|---|
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind host | `0.0.0.0` |
| Bind port | `8080` |
| Context size | `65536` |
| Service user | `maynard` |

The playbook also locks hardware clocks via `nvpmodel -m 0` (MAXN power mode) and `jetson_clocks` before deploying the systemd unit.

### Baseline Setup (`setup-agx-orin.yml`)

The initial provisioning playbook performs:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet configuration** on interface `eno1` (connection name "Wired connection 1") set to DHCP for Pi-hole reservation
- **Package installation**: curl, git, htop, tmux, cmake, build-essential, python3-venv
- **CUDA environment** via `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH and lib64 to LD_LIBRARY_PATH)
- **Power mode**: MAXN (mode 0) via `nvpmodel`
- **Clock locking**: a `jetson-clocks.service` oneshot unit runs `/usr/bin/jetson_clocks` at boot
- **Docker**: started and enabled

---

## Deployment & Wiring

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference (Qwen4-35B) |
| 8002 | raphael-rag | RAG API endpoint |
| 6333 | qdrant | Vector database |

### Systemd Units

| Unit file | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | enabled at boot |
| `raphael-rag.service` | long-running | enabled at boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS, network, packages, CUDA, power |
| `tune-agx-architect.yml` | Deploy llama-server unit for Architect role |

### Drift Detection

The `profile_infra.yaml` inventory tracks defined vs. detected state. All three services are defined as `enabled` and detected as `running` — zero drift. The future `vision-model` service is excluded from drift calculations until deployed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's developer-grade System-on-Module with a high-performance GPU, designed for edge AI workloads |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; different instruction set from x86_64 |
| **SoC** | System on Chip — all core components (CPU, GPU, memory controller) integrated into one package |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **GGUF** | A file format for storing quantized large language models, optimized for llama.cpp inference |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit Extra Small) that compresses model weights to reduce memory usage |
| **Context size** | Maximum number of tokens (word-pieces) the model can consider in a single prompt + response |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant documents before generating a response |
| **Qdrant** | An open-source vector database optimized for similarity search, used here as the RAG store |
| **systemd** | The init system and service manager on Linux; handles starting, stopping, and monitoring services |
| **oneshot** | A systemd unit type for tasks that run once and exit (like a boot-time clock lock) |
| **nvpmodel** | NVIDIA's power-mode management tool for Jetson devices; mode 0 = MAXN (maximum performance) |
| **jetson_clocks** | A Jetson utility that locks CPU, GPU, and memory clocks to their maximum frequencies |
| **MAXN** | Maximum performance power mode on Jetson — all cores and GPU run at full clock speed |
| **Drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means perfect alignment |
| **Docker** | A container platform that packages applications with their dependencies into portable images |
| **nmcli** | Command-line tool for controlling NetworkManager (network connections

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:05 PM EST.*
