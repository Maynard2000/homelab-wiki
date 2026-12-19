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

| Service | Port | Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned (on-demand, port/unit TBD in inventory).

### Inference Model

The `llama-server` service runs:

- **Model:** `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Model path:** `/opt/models/UD-IQ4_XS/`
- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Context size:** 65,536 tokens
- **Bind:** `0.0.0.0:8080` (all interfaces)
- **Service user:** `maynard`

The model is a 35-billion-parameter Mixture-of-Experts architecture (Qwen4-35B-A3B) quantized to UD-IQ4_XS format, split into two GGUF shards. The 65K context window enables deep multi-step reasoning that the tier-1 node's smaller model cannot handle.

### Power & Performance Tuning

The node is locked to maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum performance, all CPU/GPU cores active).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks at their maximum frequencies, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) and re-applied by the `tune-agx-architect.yml` playbook on demand.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

#### `setup-agx-orin.yml` — Baseline Provisioning

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | Ethernet `eno1`, DHCP via "Wired connection 1" (Pi-hole reservation) |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets `PATH` and `LD_LIBRARY_PATH` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot at boot) |
| Docker | Started and enabled |

#### `tune-agx-architect.yml` — Inference Tuning

| Task | Detail |
|---|---|
| Power/clocks | Re-applies `nvpmodel -m 0` + `jetson_clocks` |
| systemd unit | Deploys `llama-server.service` with full CUDA inference config |
| Model | Qwen4-35B-A3B, 65K ctx, bound to `0.0.0.0:8080` |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (`multi-user.target`) |
| `llama-server.service` | long-running | Manual/enable |
| `qdrant.service` | long-running | Enabled at boot |
| `raphael-rag.service` | long-running | Enabled at boot |

### Drift & Recovery

The node currently reports `drift: present` with `detected: unreachable`. When the node comes back online, discovery will re-populate the `detected` roles and services. The RAG knowledge hits confirm that when reachable, all three services (qdrant, raphael-rag, llama-server) are observed running with the Qwen4-35B model loaded — matching defined intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents to an LLM before generating answers |
| **GGUF** | GPT-Generated Unified Format — file format for storing quantized LLM weights used by llama.cpp |
| **UD-IQ4_XS** | Ultra-Dense 4-bit Importance-Quantized Extra-Small — a quantization scheme that compresses model weights to ~4 bits while preserving quality |
| **MoE** | Mixture of Experts — model architecture where only a subset of parameters activates per token (A3B = 3B active params) |
| **Context size** | Maximum number of tokens the model can "see" at once (input + output combined) |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform for GPU-accelerated computing |
| **systemd** | Init system and service manager for Linux; manages startup, dependencies, and

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:18 PM EST.*
