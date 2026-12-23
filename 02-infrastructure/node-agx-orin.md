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

Three systemd services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| Qdrant | 6333 | `qdrant.service` | enabled / running |
| raphael-rag | 8002 | `raphael-rag.service` | enabled / running |
| llama-server | 8080 | `llama-server.service` | enabled / running |

A future **vision-model** service is planned (on-demand state) but not yet deployed.

### LLM Configuration

The `llama-server` instance is tuned as the **Architect node** via the `tune-agx-architect.yml` playbook:

| Setting | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

The model is a **35B-parameter Mixture-of-Experts** (Qwen4-35B-A3B) quantized to [UD-IQ4_XS](/glossary#ud-iq4-xs) format, split into two [GGUF](/glossary#gguf) shards. The server loads shard 00001 and streams shard 00002 as needed.

### Power & Clock Management

The node runs at **maximum performance** through two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum performance).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks at their maximum frequencies.

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clocks are locked on every boot. The `tune-agx-architect.yml` playbook also re-applies both settings before deploying the inference unit, guaranteeing consistent performance.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
- **Ethernet** (`eno1`, "Wired connection 1") configured for DHCP with a Pi-hole reservation.
- **CUDA environment** exported in `/etc/profile.d/cuda.sh` (`PATH` and `LD_LIBRARY_PATH`).
- **Baseline packages**: curl, git, htop, tmux, cmake, build-essential, python3-venv.
- **[Docker](/glossary#docker)** started and enabled.
- **Safe apt upgrades** applied on first run.

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit | Purpose |
|---|---|
| `llama-server.service` | CUDA inference server (Architect role) |
| `qdrant.service` | Vector database for RAG retrieval |
| `raphael-rag.service` | RAG API layer (queries Qdrant) |
| `jetson-clocks.service` | Oneshot: locks clocks at boot |

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, packages, CUDA, power) |
| `tune-agx-architect.yml` | Deploy/update llama-server unit for tier-2 role |

The `tune-agx-architect.yml` playbook copies the systemd unit to `/etc/systemd/system/llama-server.service`, sets the model path, context size, and bind address, then reloads and restarts the service. It runs as user `maynard` with `become: true`.

### Drift Detection

`profile_infra.yaml` compares **defined** (operator intent) against **detected** (machine-observed) state. All three services match — ports, states, and the loaded model (`Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`) are confirmed. Drift is `none`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all major computing components integrated onto a single circuit board. |
| **nvgpu** | NVIDIA GPU kernel driver for Jetson/embedded platforms. |
| **GGUF** | A file format for storing quantized LLM weights, designed for llama.cpp. |
| **UD-IQ4_XS** | A quantization scheme (Unsloth Dynamic 4-bit, Extra Small) that compresses model weights to reduce memory usage. |
| **MoE** | Mixture of Experts — an architecture where only a subset of model parameters activate per token, giving large capacity with lower compute cost. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant context before generating a response. |
| **Qdrant** | An open-source vector database optimized for similarity search, used here as the RAG store. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration. |
| **nvpmodel** | NVIDIA's power-mode management tool on Jetson devices; mode 0 = MAXN (maximum performance). |
| **jetson_clocks** | A Jetson utility that locks CPU

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:21 PM EST.*
