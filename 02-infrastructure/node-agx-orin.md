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
| llama-server | 8080 | `llama-server.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| qdrant | 6333 | `qdrant.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split across two GGUF shards. The model path is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

Key inference parameters (from the tuning playbook):

| Parameter | Value |
|---|---|
| Context size | 65,536 tokens |
| Bind address | `0.0.0.0` |
| Bind port | 8080 |
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Service user | `maynard` |

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) and re-applied by the `tune-agx-architect.yml` playbook before deploying the inference unit.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**`setup-agx-orin.yml`** — Baseline provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up `Wired connection 1` (interface `eno1`) via DHCP for Pi-hole reservation
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment (`/etc/profile.d/cuda.sh`) — adds `/usr/local/cuda/bin` to `PATH` and `/usr/local/cuda/lib64` to `LD_LIBRARY_PATH`
- Sets power mode to MAXN and creates `jetson-clocks.service` for boot-time clock locking
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** — Inference role tuning:

- Re-applies `nvpmodel -m 0` and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit configured for the Architect role (Qwen4-35B, 65k context, CUDA inference)

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector store) | HTTP |

### Systemd Units

| Unit file | Purpose |
|---|---|
| `llama-server.service` | CUDA inference server for Qwen4-35B |
| `raphael-rag.service` | RAG knowledge-retrieval API |
| `qdrant.service` | Vector database engine |
| `jetson-clocks.service` | Boot-time clock lock (oneshot) |

All service units reside in `/etc/systemd/system/` and are managed via Ansible `copy` tasks with `mode: "0644"`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line designation for high-performance Jetson modules (Advanced GPU eXperience) |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **GGUF** | A binary file format for storing quantized large language models, used by llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math workloads |
| **IQ4_XS** | A quantization scheme (importance-weighted 4-bit, extra-small) that reduces model size while preserving accuracy |
| **LLM** | Large Language Model — a neural network trained on text to generate and reason about language |
| **MAXN** | Maximum Performance power mode on Jetson devices (mode 0), unlocking all hardware clocks |
| **nGPU** | NVIDIA GPU — the integrated graphics/accelerator core on Jetson SoCs |
| **nvpmodel** | NVIDIA's command-line tool for setting power modes on Jetson devices |
| **Pi-hole** | A network-level ad blocker that acts as a DNS server; the Jetson's DHCP reservation ensures a stable IP |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an LLM to improve factual accuracy |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on one die |
| **UD** | Unsloth Dynamic — a quantization method that preserves important weights during compression |
| **UD-IQ4_XS** | Unsloth Dynamic importance-weighted 4-bit quantization, extra-small variant |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory frequencies to maximum for sustained performance |

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:48 AM EST.*
