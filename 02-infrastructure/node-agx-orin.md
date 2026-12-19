# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — Qdrant vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

---

## Configuration & Components

### Services

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | llama-server.service | enabled |
| raphael-rag | 8002 | raphael-rag.service | enabled |
| qdrant | 6333 | qdrant.service | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to 4-bit using Unsloth Dynamic IQ4_XS. The model is split across two GGUF shards stored at `/opt/models/UD-IQ4_XS/`. The server binds to `0.0.0.0:8080` with a **65,536-token context window**, enabling deep multi-step reasoning and long-document analysis.

### RAG Stack

- **Qdrant** (port 6333) — vector similarity search engine for embedding storage and retrieval.
- **raphael-rag** (port 8002) — the RAG API layer that orchestrates retrieval-augmented generation, feeding context from Qdrant into the inference pipeline.

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0) with **locked clocks** via `jetson_clocks`. A dedicated `jetson-clocks.service` ensures maximum performance is applied at every boot.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Configuration**

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | Ethernet `eno1` set to DHCP via `nmcli` |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA paths | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot, multi-user.target) |
| Docker | Started and enabled |

**2. `tune-agx-architect.yml` — Inference Tuning**

| Task | Detail |
|---|---|
| Power | `nvpmodel -m 0` + `jetson_clocks` (idempotent) |
| Systemd unit | Deploys `llama-server.service` to `/etc/systemd/system/` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080`, context size 65536 |
| Service user | `maynard` |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector store) | HTTP/gRPC |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| llama-server.service | long-running | CUDA inference server |
| qdrant.service | long-running | Vector database |
| raphael-rag.service | long-running | RAG orchestration API |
| jetson-clocks.service | oneshot | Lock CPU/GPU clocks at boot |

### Drift & Recovery

The node currently reports `drift: present` with `detected: unreachable`. When the node comes back online, discovery will re-populate the `detected` roles and services in `profile_infra.yaml`. The defined intent (all three services enabled, tier-2-deep-strategist role) remains the authoritative target.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules |
| **ARM64 / aarch64** | A 64-bit processor architecture designed for efficiency; used in mobile devices, embedded systems, and NVIDIA Jetson boards |
| **CUDA** | NVIDIA's parallel computing platform and API that lets software use the GPU for general-purpose processing |
| **Docker** | A platform for running applications in lightweight, isolated containers |
| **GGUF** | A file format for storing large language models optimized for use with llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math, repurposed here for AI inference |
| **IQ4_XS** | A specific 4-bit quantization scheme (Extra Small) that compresses model weights to reduce memory usage |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and reason about language |
| **LD_LIBRARY_PATH** | An environment variable telling the OS where to find shared libraries at runtime |
| **MAXN** | NVIDIA Jetson's maximum-performance power mode, unlocking all CPU and GPU cores at full clock |
| **nGPU** | NVIDIA GPU — the integrated graphics/accelerator on the Jetson SoC |
| **nmcli** | Command-line tool for controlling NetworkManager (network connections) on Linux |
| **nvpmodel** | NVIDIA's command-line utility for switching power modes on Jetson devices |
| **Qdrant** | An

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:29 PM EST.*
