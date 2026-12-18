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
| Qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Model Configuration

The `llama-server` instance is tuned for the **Architect** role via the `tune-agx-architect.yml` playbook:

| Parameter | Value |
|---|---|
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

The model is a two-shard GGUF file; the first shard (`00001-of-00002`) is referenced in the systemd unit. The loaded model is confirmed in `profile_infra.yaml` status as `:8080 -> Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.

### Power & Performance Tuning

The node runs at **maximum performance** through two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot, `After=multi-user.target`, `RemainAfterExit=yes`) and re-applied by the `tune-agx-architect.yml` playbook before deploying the inference unit.

---

## Deployment & Wiring

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The initial provisioning playbook configures the node from a fresh state:

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | `eno1` via `nmcli`, DHCP ("Wired connection 1") |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets `PATH` and `LD_LIBRARY_PATH` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot at boot) |
| Docker | Started and enabled |

### Architect Tuning Playbook (`tune-agx-architect.yml`)

This playbook deploys the inference-specific configuration:

1. **Power lock** — re-applies `nvpmodel -m 0` and `jetson_clocks` (idempotent).
2. **Systemd unit** — writes `/etc/systemd/system/llama-server.service` with the full CUDA inference command, binding to `0.0.0.0:8080` with 65,536-token context.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | Qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (OpenAI-compat) |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (`multi-user.target`) |
| `llama-server.service` | long-running | Boot (`network.target`) |
| `qdrant.service` | long-running | Boot |
| `raphael-rag.service` | long-running | Boot |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **GGUF** | A binary file format for storing quantized large language models, optimized for CPU/GPU inference with the llama.cpp ecosystem. |
| **GPU** | Graphics Processing Unit — a parallel processor originally for graphics, now widely used for AI/ML acceleration. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents (retrieved from a vector store) into an LLM's context to improve factual accuracy. |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single board. |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense, 4-bit, Extra Small) that compresses model weights to reduce memory usage while preserving quality. |
| **aarch64** | The 64-bit ARM architecture, used by Apple Silicon, AWS Graviton, and NVIDIA Jetson boards. |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface, exposing GPU compute capabilities on Jetson platforms. |
| **MAXN** | NVIDIA Jetson's maximum-performance power mode (mode 0), enabling all CPU/GPU cores at full clock speed. |
| **`jetson_clocks`** | A Jetson utility that locks CPU, GPU, and EMC (external memory controller) frequencies to their maximum values. |
| **oneshot** | A systemd service type that runs a single command to completion rather than a

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:31 PM EST.*
