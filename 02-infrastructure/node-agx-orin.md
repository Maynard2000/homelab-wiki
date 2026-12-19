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
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to 4-bit using Unsloth Dynamic IQ4_XS. The model is split across two GGUF shards:

- `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf`

Model path: `/opt/models/UD-IQ4_XS/`

Binary path: `/opt/llama.cpp/build/bin/llama-server`

Context window: **65,536 tokens** — enabling deep multi-step reasoning and long-document analysis.

### Power & Performance Tuning

The node runs at maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum performance, all CPU cores and GPU clocks unlocked).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` systemd unit and re-applied by the `tune-agx-architect.yml` playbook.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node configuration:

- Configures passwordless sudo for the `maynard` user
- Sets up `Wired connection 1` (interface `eno1`) via NetworkManager for DHCP reservation with Pi-hole
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) in `/etc/profile.d/cuda.sh`
- Sets power mode to MAXN and creates `jetson-clocks.service` for boot-time clock locking
- Ensures Docker is started and enabled

**2. `tune-agx-architect.yml` — Inference Role Tuning**

This playbook deploys the `llama-server` systemd unit configured for the Architect role:

- Re-applies `nvpmodel -m 0` and `jetson_clocks`
- Writes `/etc/systemd/system/llama-server.service` with the full inference configuration
- Binds to `0.0.0.0:8080` (all interfaces)
- Sets context size to 65,536 tokens
- Runs as user `maynard`

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant vector DB | HTTP/gRPC |
| 8002 | raphael-rag API | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit | Purpose |
|---|---|
| `qdrant.service` | Vector database for RAG |
| `raphael-rag.service` | RAG API server |
| `llama-server.service` | CUDA inference (Qwen4-35B) |
| `jetson-clocks.service` | Boot-time clock lock |

### Drift & Recovery

Current drift: **present** (node unreachable at last discovery). The defined state in `profile_infra.yaml` is authoritative. When the node comes back online, discovery should confirm all three services running and the Qwen4-35B model loaded on port 8080. If services fail to start, re-run `tune-agx-architect.yml` to redeploy the systemd unit.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's "Automotive-grade eXcellence" product line — high-performance embedded computing modules |
| **SoC** | System on a Chip — all major computing components integrated onto a single chip |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents to an LLM before it answers, improving accuracy |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp to store quantized model weights |
| **UD-IQ4_XS** | Unsloth Dynamic 4-bit Extreme Small — a quantization scheme that compresses model weights to ~4 bits per parameter while preserving quality |
| **Context window** | The maximum number of tokens (word-pieces) the model can "see" at once — 65,536 tokens ≈ ~50,000 words |
| **MAXN** | Maximum Performance power mode on Jetson — unlocks all CPU cores and GPU clocks |
| **`nvpmodel`** | NVIDIA command-line tool to switch Jetson power modes |
| **`jetson_clocks`** | NVIDIA utility that locks all clocks to maximum frequency for consistent peak performance |
| **systemd** | The init system and service

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:00 PM EST.*
