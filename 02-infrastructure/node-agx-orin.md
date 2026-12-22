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

A future **vision-model** service is planned (on-demand state) but not yet deployed.

### LLM Inference — llama-server

The `llama-server` unit runs the llama.cpp CUDA inference server configured for the Architect role:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080`
- **Context size:** 65,536 tokens
- **Service user:** `maynard`

The model is a 35B-parameter Qwen4 variant using UD-IQ4_XS quantization split into two [GGUF](/glossary#gguf) shards. The 65K context window enables deep multi-step reasoning that the tier-1 node's smaller model cannot handle.

### Power & Clock Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

1. **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at maximum frequency).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking during inference.

These are applied both at boot (via a dedicated `jetson-clocks.service` oneshot unit) and re-applied by the tuning playbook when reconfiguring the Architect role.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via NetworkManager for DHCP reservation (Pi-hole)
- CUDA environment variables set in `/etc/profile.d/cuda.sh` (PATH + LD_LIBRARY_PATH)
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- [Docker](/glossary#docker) service enabled and started
- `jetson-clocks.service` created and enabled for boot-time clock locking

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM API) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector DB) | HTTP |

### Systemd Units

| Unit | Purpose |
|---|---|
| `llama-server.service` | CUDA inference server (Architect) |
| `raphael-rag.service` | RAG knowledge-retrieval API |
| `qdrant.service` | Vector database engine |
| `jetson-clocks.service` | Boot-time clock lock (oneshot) |

### Ansible Playbooks

| Playbook | Role |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, packages, CUDA, Docker) |
| `tune-agx-architect.yml` | Power/clock tuning + llama-server unit deployment |

### Drift Detection

`profile_infra.yaml` compares **defined** (operator intent) against **detected** (machine-observed) state. All three services match — ports are listening, units are running, and the loaded model (`Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`) matches the defined configuration. Drift is reported as `none`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all core computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and API for GPU-accelerated computing |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp to store quantized model weights |
| **UD-IQ4_XS** | Ultra-Dense 4-bit Importance Quantization (Extra Small) — a quantization scheme that compresses model weights to ~4 bits while preserving quality |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents from a vector store into an LLM's context to improve factual accuracy |
| **Qdrant** | An open-source vector database optimized for fast similarity search over embeddings |
| **nvgpu** | NVIDIA GPU kernel driver — the Linux driver exposing the Jetson's GPU to userspace |
| **nvpmodel** | NVIDIA Power Model tool — CLI utility to switch the Jetson between predefined power/performance modes |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum frequency for sustained peak performance |
| **MAXN** | Maximum Performance power mode (mode 0) on Jetson devices — enables all cores at highest clock |
| **systemd** | The init system and service manager on Linux — handles boot, service lifecycle, and dependencies |
| **oneshot** | A systemd service type for tasks that run once and exit (as opposed to long-running daemons) |
| **Docker** | A container platform that packages applications with their dependencies into portable, isolated containers |
| **a

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:32 AM EST.*
