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
| qdrant | 6333 | qdrant.service | enabled |
| raphael-rag | 8002 | raphael-rag.service | enabled |
| llama-server | 8080 | llama-server.service | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter model quantized to UD-IQ4_XS format, split across two GGUF shards. The model is served at port `8080` with a **65,536-token context window**, tuned for deep architectural reasoning rather than fast code completion.

### RAG Stack

- **Qdrant** (port `6333`) — vector database for semantic search and retrieval.
- **raphael-rag** (port `8002`) — API layer that orchestrates retrieval-augmented generation, feeding context to the inference engine.

Together these form a self-contained RAG pipeline on the same node, minimizing network hops between retrieval and generation.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Configuration**

This playbook provisions the node from a fresh state:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
- **Ethernet** (`eno1`, "Wired connection 1") configured for DHCP with a Pi-hole reservation — no static IP on the node itself.
- **System packages** installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH and `lib64` to LD_LIBRARY_PATH).
- **Power mode** set to MAXN (`nvpmodel -m 0`) for maximum GPU/CPU clocks.
- **`jetson-clocks.service`** — a oneshot systemd unit that locks CPU/GPU clocks to maximum on every boot (`After=multi-user.target`).
- **Docker** started and enabled.

**2. `tune-agx-architect.yml` — Inference Tuning**

This playbook configures `llama-server` for the Architect role:

- **Power & clocks**: runs `nvpmodel -m 0` and `jetson_clocks` to ensure MAXN mode.
- **Systemd unit** deployed to `/etc/systemd/system/llama-server.service` with description "llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)".
- **Key variables**:

| Variable | Value |
|---|---|
| service_user | `maynard` |
| llama_bin | `/opt/llama.cpp/build/bin/llama-server` |
| model_path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| bind_host | `0.0.0.0` |
| bind_port | `8080` |
| ctx_size | `65536` |

The server binds to all interfaces on port `8080`, making it reachable from other homelab nodes for inference requests.

### Port Summary

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector DB (semantic search) |
| 8002 | raphael-rag | RAG API orchestration |
| 8080 | llama-server | LLM inference (Qwen4-35B) |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| jetson-clocks.service | oneshot | Boot (multi-user.target) |
| llama-server.service | long-running | Boot (after network.target) |
| qdrant.service | long-running | Boot |
| raphael-rag.service | long-running | Boot |

### Drift & Remediation

The node is currently **unreachable** at discovery time (`detected: unreachable`, `drift: present`). The defined state in `profile_infra.yaml` is authoritative. Once the node comes back online, a discovery run should confirm all three services are running and the Qwen4-35B model is loaded on port `8080`. If drift persists, re-run `setup-agx-orin.yml` followed by `tune-agx-architect.yml` to reconcile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all core computing components integrated onto a single chip. |
| **GPU** | Graphics Processing Unit — a processor optimized for parallel math, used here for AI inference. |
| **nvgpu** | NVIDIA GPU — the kernel driver/module for NVIDIA graphics hardware. |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized LLM weights, used by llama.cpp. |
| **UD-IQ4_XS** | A specific quantization scheme (Ultra-Dense 4-bit Extra Small) that compresses model weights to reduce memory usage. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given retrieved documents as context before generating a response. |
| **Qdrant** | An open-source vector database optimized for fast similarity search

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:45 AM EST.*
