# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG pipeline** (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

No drift exists between defined and detected state — the node matches its intended configuration exactly.

---

## Configuration & Components

### Services

Three services run persistently on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit File | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled / running |
| raphael-rag | 8002 | `raphael-rag.service` | enabled / running |
| llama-server | 8080 | `llama-server.service` | enabled / running |

A future **vision-model** service is planned (on-demand, not yet deployed).

### Loaded Model

The `llama-server` instance serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model stored at `/opt/models/UD-IQ4_XS/`. The binary lives at `/opt/llama.cpp/build/bin/llama-server` and binds to `0.0.0.0:8080` with a context window of **65 536 tokens**.

### Power & Performance Tuning

The node runs in **MAXN power mode** (mode 0) with clocks locked to maximum via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`, ensuring clocks are locked on every boot.
2. **Ansible playbook re-tuning** (`tune-agx-architect.yml`) — re-applies `nvpmodel -m 0` and `jetson_clocks` whenever the Architect role is reconfigured, guaranteeing consistent performance.

### CUDA Environment

CUDA paths are configured system-wide via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

---

## Deployment & Wiring

### Network Configuration

| Setting | Value |
|---|---|
| Static IP | `192.168.1.128/24` |
| Gateway | `192.168.1.1` |
| DNS | `192.168.1.2`, `1.1.1.1` |
| Interface | `eno1` (Wired connection 1) |

Network is managed via **NetworkManager** (`nmcli`). The static IP is applied through the `setup-agx-orin.yml` playbook using the `community.general.nmcli` module.

### User & Access

The service user is `maynard`, configured with passwordless sudo via `/etc/sudoers.d/maynard`.

### Ansible Playbooks

Two playbooks govern `agx-orin`:

**`setup-agx-orin.yml`** — Baseline provisioning:
- Configures static IP, DNS, and gateway
- Sets passwordless sudo for `maynard`
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment paths
- Sets MAXN power mode and creates `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** — Role-specific tuning:
- Re-applies MAXN power mode and locked clocks
- Deploys the `llama-server.service` systemd unit configured for the Architect role (Qwen4-35B, 65536 context, bind `0.0.0.0:8080`)

### systemd Unit: llama-server

The deployed unit file (`/etc/systemd/system/llama-server.service`) is described as:

> *llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)*

It starts after `network.target`, runs as user `maynard`, and invokes the llama-server binary with the model path, context size, and bind address specified in the playbook variables.

### Drift Status

| State | Value |
|---|---|
| Defined | active |
| Detected | active |
| Drift | **none** |

The node is fully aligned with its declared intent — no configuration drift detected.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance ARM-based system-on-chip designed for edge AI and robotics workloads. |
| **SoC** | System on a Chip — all computing components (CPU, GPU, memory controller) integrated onto a single chip. |
| **aarch64** | 64-bit ARM architecture; the instruction set used by the Jetson's processor. |
| **nvgpu** | NVIDIA GPU driver/kernel module for Jetson platforms. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before answering, improving factual accuracy. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp. |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Deep 4-bit, Extra Small) that compresses model weights to reduce memory usage with minimal quality loss. |
| **Context window** | The maximum number of tokens (word fragments) the model can "see" at once — here, 65 536 tokens. |
| **MAXN** | Maximum Performance power mode on Jetson devices — unlocks all CPU/GPU cores at highest clock speeds. |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to their maximum frequencies for consistent

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:55 AM EST.*
