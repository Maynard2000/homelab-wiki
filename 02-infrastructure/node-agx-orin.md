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

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | qdrant.service | running |
| raphael-rag | 8002 | raphael-rag.service | running |
| llama-server | 8080 | llama-server.service | running |

The **llama-server** instance is loaded with model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, served from `/opt/models/UD-IQ4_XS/`. A future **vision-model** service is planned in on-demand mode (port and unit TBD).

### Inference Stack

The `llama-server` is configured via the `tune-agx-architect.yml` Ansible playbook with these key parameters:

| Parameter | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65 536 tokens |
| Service user | `maynard` |

The systemd unit description reads: *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"*, confirming this node's architect-tier role.

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins CPU, GPU, and memory frequencies to their maximum supported values.

Both are enforced at boot via a dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) and re-applied by the tuning playbook on each run.

---

## Deployment & Wiring

### Network Configuration

The baseline setup playbook (`setup-agx-orin.yml`) configures static networking:

| Setting | Value |
|---|---|
| Static IP | `192.168.1.128/24` |
| Gateway | `192.168.1.1` |
| DNS | `192.168.1.2`, `1.1.1.1` |
| Interface | `eno1` (Wired connection 1) |

Network is managed via **NetworkManager** (`nmcli`), with the connection reloaded after any change.

### Baseline Setup Playbook

`setup-agx-orin.yml` performs the initial provisioning:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
2. **Static IP** assignment on `eno1`.
3. **System packages**: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
4. **CUDA environment**: `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
5. **Power mode**: `nvpmodel -m 0` + `jetson_clocks` locked at boot.
6. **Docker**: started and enabled.

### Tuning Playbook

`tune-agx-architect.yml` re-applies performance settings and deploys the `llama-server.service` systemd unit with the full Architect-role configuration (model path, context size, bind address).

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (Qwen4-35B) |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all major computing components integrated onto a single circuit board. |
| **GPU** | Graphics Processing Unit — a processor optimised for parallel math, widely used for AI inference. |
| **nvgpu** | NVIDIA GPU driver/kernel module enabling GPU compute on Jetson devices. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and API for GPU-accelerated computing. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an LLM to ground its answers. |
| **LLM** | Large Language Model — a neural network trained on text, capable of generation and reasoning. |
| **GGUF** | A file format for storing quantised LLM weights, used by llama.cpp. |
| **IQ4_XS** | A quantisation scheme (4-bit, extra-small) that compresses model weights to reduce memory usage. |
| **Context size** | The maximum number of tokens (word-pieces) the model can consider at once during inference. |
| **Tier-1 / Tier-2** | Homelab role labels: tier-1 = fast, lightweight inference; tier-2 = deep, large-model reasoning. |
| **Drift** | Mismatch between defined (intended) configuration and detected (actual) state. |
| **systemd** | The init system and service manager on Linux; manages unit files for daemons. |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks). |
| **nvpmodel** | NVIDIA command-line tool to set power/clock modes on Jetson devices. |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum for sustained performance. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:01 AM EST.*
