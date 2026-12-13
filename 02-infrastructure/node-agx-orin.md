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
| qdrant | 6333 | `qdrant.service` | enabled / running |
| raphael-rag | 8002 | `raphael-rag.service` | enabled / running |
| llama-server | 8080 | `llama-server.service` | enabled / running |

A future **vision-model** service is planned (on-demand, port TBD) to support the vision-inference role.

### Inference Model

The `llama-server` instance loads the **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** model — a quantized GGUF file stored at `/opt/models/UD-IQ4_XS/`. The server binary lives at `/opt/llama.cpp/build/bin/llama-server` and binds to `0.0.0.0:8080` with a context window of **65 536 tokens**, tuned specifically for the Architect role via the `tune-agx-architect.yml` playbook.

### Power & Performance Tuning

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated `jetson-clocks.service` ensures clocks are re-applied on every boot. The `tune-agx-architect.yml` playbook also enforces both settings before deploying the systemd unit, providing a belt-and-suspenders approach.

### CUDA Environment

CUDA paths are configured system-wide via `/etc/profile.d/cuda.sh`, exporting `/usr/local/cuda/bin` into `PATH` and `/usr/local/cuda/lib64` into `LD_LIBRARY_PATH`. This ensures all users and services can locate CUDA binaries and shared libraries without per-user configuration.

---

## Deployment & Wiring

### Network Configuration

The node is configured with a **static IPv4 address** via NetworkManager (`nmcli`):

| Setting | Value |
|---|---|
| IP address | `192.168.1.128/24` |
| Gateway | `192.168.1.1` |
| DNS servers | `192.168.1.2`, `1.1.1.1` |
| Interface | `eno1` (Wired connection 1) |

The connection is managed under the NetworkManager profile named "Wired connection 1".

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**`setup-agx-orin.yml`** — Baseline provisioning:
- Configures passwordless sudo for the `maynard` user
- Sets static IP via `nmcli`
- Runs `apt update` and safe upgrades
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Deploys CUDA environment profile
- Sets MAXN power mode and creates `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** — Role-specific tuning:
- Enforces MAXN power mode and locked clocks
- Deploys the `llama-server.service` systemd unit configured for the Qwen4-35B Architect role with 65 536-token context, binding to `0.0.0.0:8080`

Both playbooks target `hosts: agx-orin` with `become: true` (root privileges).

### Systemd Units

| Unit | Purpose |
|---|---|
| `jetson-clocks.service` | Oneshot; locks CPU/GPU clocks at boot |
| `llama-server.service` | CUDA inference server (Qwen4-35B) |
| `qdrant.service` | Vector database for RAG |
| `raphael-rag.service` | RAG API layer |

All units are enabled at boot. The `jetson-clocks.service` uses `Type=oneshot` with `RemainAfterExit=yes` and is ordered `After=multi-user.target`.

### Drift Status

The node reports **zero drift** — defined, detected, and future states are all `active`, and all three services are confirmed running with the expected model loaded on port 8080.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance ARM-based system-on-chip designed for edge AI and robotics workloads. |
| **aarch64** | The 64-bit ARM processor architecture (also called ARM64), as opposed to x86_64 used in typical desktop CPUs. |
| **SoC** | System on Chip — an entire computer (CPU, GPU, memory controller, I/O) integrated onto a single chip. |
| **nvgpu** | NVIDIA's kernel-level GPU driver module, used here to denote the Orin's integrated GPU accelerator. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and programming model for general-purpose GPU computing. |
| **GGUF** | A binary file format for storing large language models, optimized for use with llama.cpp and similar inference runtimes. |
| **IQ4_XS** | A quantization scheme (4-bit with extra-small block size) that compresses model weights to reduce memory usage while preserving quality. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector store before generating a response, improving factual accuracy. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **MAXN** | Maximum Performance mode on Jetson devices — unlocks all CPU

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:07 PM EST.*
