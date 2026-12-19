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

### Loaded Model

The `llama-server` instance on port 8080 serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a two-shard GGUF model at UD-IQ4_XS quantization, stored at `/opt/models/UD-IQ4_XS/`. The binary lives at `/opt/llama.cpp/build/bin/llama-server`.

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum supported frequencies.

A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

This playbook performs initial node configuration:

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | Ethernet `eno1` via `Wired connection 1` (DHCP) |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA paths | `/etc/profile.d/cuda.sh` sets `PATH` and `LD_LIBRARY_PATH` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot, enabled) |
| Docker | Started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook configures `llama-server` for the Architect (tier-2) role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying the systemd unit, ensuring the node is at full power when inference begins.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant vector DB | HTTP |
| 8002 | raphael-rag API | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector database |
| `raphael-rag.service` | long-running | RAG API backend |
| `jetson-clocks.service` | oneshot | Lock clocks at boot |

All long-running services are set to `enabled` state, ensuring they start on boot.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules (Advanced GPU eXperience). |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **GGUF** | A binary file format optimized for storing and serving machine learning models (especially those used with llama.cpp). Supports memory-mapped loading and quantized tensors. |
| **GPU** | Graphics Processing Unit — a specialized electronic circuit designed to rapidly manipulate memory to accelerate math for graphics and, increasingly, AI workloads. |
| **LD_LIBRARY_PATH** | An environment variable specifying additional directories where the dynamic linker searches for shared libraries at runtime. |
| **LLM** | Large Language Model — a machine learning model trained on vast text corpora to generate and reason about human language. |
| **MAXN** | Maximum Power Now — the highest Jetson power mode (mode 0), unlocking all available CPU/GPU clock speeds for peak throughput. |
| **nGPU** | NVIDIA GPU — the kernel-level driver interface for NVIDIA graphics hardware on Tegra/Jetson platforms. |
| **nvpmodel** | NVIDIA Power Model — a Jetson CLI tool that switches between predefined power/clock configurations (modes). |
| **Qdrant** | An open-source vector similarity search engine used to store and query embedding vectors for retrieval-augmented generation. |
| **RAG** | Retrieval-Augmented Generation — an architecture pattern where an LLM's response is grounded by fetching relevant documents from a vector store before generating output. |
| **SoC** | System on a Chip — an integrated circuit that combines all components of a computer (CPU, GPU, memory controller, I/O) into a single package. |
| **UD-IQ

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:19 PM EST.*
