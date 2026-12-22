# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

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

Three systemd-managed services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

A future **vision-model** service is planned (on-demand, port/unit TBD in inventory).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter MoE model quantized to UD-IQ4_XS format, split across two GGUF shards. Key tuning parameters from the `tune-agx-architect.yml` playbook:

| Parameter | Value |
|---|---|
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

### Power & Performance Tuning

The node runs at **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`, `WantedBy=multi-user.target`) and re-applied by the `tune-agx-architect.yml` playbook before deploying the inference unit.

### CUDA Environment

CUDA paths are configured globally via `/etc/profile.d/cuda.sh`:

```
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

This ensures all shells and systemd services can locate CUDA binaries and shared libraries.

---

## Deployment & Wiring

### Network Configuration

The node uses **Wired connection 1** on interface `eno1` with DHCP (`method4: auto`). A Pi-hole DHCP reservation assigns a stable IP. The connection is managed via NetworkManager (`nmcli`).

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**`setup-agx-orin.yml`** — Baseline provisioning:

- Passwordless sudo for user `maynard` (`/etc/sudoers.d/maynard`)
- Ethernet DHCP configuration via `nmcli`
- `apt` cache update and safe upgrades
- Baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- CUDA environment variables in `/etc/profile.d/cuda.sh`
- `nvpmodel -m 0` (MAXN power mode)
- `jetson-clocks.service` for boot-time clock locking
- [Docker](/glossary#docker) service started and enabled

**`tune-agx-architect.yml`** — Inference role tuning:

- Re-applies `nvpmodel -m 0` and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit with Architect-role parameters (model path, context size, bind address)

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference API |
| 8002 | raphael-rag | RAG knowledge API |
| 6333 | qdrant | Vector database |

### Drift Detection

`profile_infra.yaml` continuously compares **defined** (operator intent) against **detected** (machine-observed) state. All three services match — ports, states, and loaded model are confirmed. Drift is `none`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC (System on Chip) designed for edge AI and robotics workloads. |
| **aarch64** | The 64-bit ARM processor architecture, as opposed to x86_64 used in typical desktops/servers. |
| **SoC** | System on Chip — all core computing components (CPU, GPU, memory controller) integrated onto a single chip. |
| **MoE** | Mixture of Experts — a model architecture where only a subset of "expert" sub-networks activate per token, giving large capacity with lower compute cost. |
| **GGUF** | The file format used by llama.cpp to store quantized model weights. |
| **UD-IQ4_XS** | A quantization scheme (Unsloth Dynamic 4-bit, Extra Small) that compresses model weights to ~4 bits per parameter, drastically reducing memory usage. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector store before generating a response, improving factual accuracy. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings used in RAG pipelines. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **nvpmodel** | NVIDIA's power-mode management tool for Jetson devices; mode

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:47 AM EST.*
