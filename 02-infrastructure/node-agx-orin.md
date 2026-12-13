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

The **llama-server** instance is loaded with model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, served from `/opt/models/UD-IQ4_XS/`. It binds to `0.0.0.0:8080` with a context window of **65 536 tokens**, making it the homelab's primary deep-reasoning endpoint.

A future **vision-model** service is planned (state: on-demand) but not yet deployed.

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **nvpmodel mode 0 (MAXN)** — sets the SoC power envelope to its highest clock configuration.
2. **jetson_clocks** — locks CPU, GPU, and memory clocks to maximum frequencies, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot unit, `RemainAfterExit=yes`) and are also re-applied by the `tune-agx-architect.yml` playbook before deploying the llama-server unit.

### Network Configuration

| Setting | Value |
|---|---|
| Static IP | 192.168.1.128/24 |
| Gateway | 192.168.1.1 |
| DNS | 192.168.1.2, 1.1.1.1 |
| Interface | eno1 ("Wired connection 1") |

Network is managed via **NetworkManager** (`nmcli`). The static IP is applied through the `setup-agx-orin.yml` baseline playbook.

### CUDA Environment

CUDA paths are configured system-wide via `/etc/profile.d/cuda.sh`:

- `PATH` includes `/usr/local/cuda/bin`
- `LD_LIBRARY_PATH` includes `/usr/local/cuda/lib64`

This ensures all users and services can locate CUDA binaries and shared libraries without per-service configuration.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node setup:

- Configures passwordless sudo for user `maynard`
- Sets static IP via `nmcli` on interface `eno1`
- Updates apt cache and applies safe upgrades
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Writes CUDA environment profile
- Sets Jetson power mode to MAXN (`nvpmodel -m 0`)
- Creates and enables `jetson-clocks.service` for boot-time clock locking
- Ensures Docker is started and enabled

**2. `tune-agx-architect.yml` — Architect Role Tuning**

This playbook configures the node for its tier-2 deep strategist role:

- Re-applies MAXN power mode and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit with:
  - Binary: `/opt/llama.cpp/build/bin/llama-server`
  - Model: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
  - Bind: `0.0.0.0:8080`
  - Context size: `65536`
  - Service user: `maynard`

### systemd Units

| Unit | Type | Purpose |
|---|---|---|
| jetson-clocks.service | oneshot | Lock clocks at boot |
| llama-server.service | long-running | CUDA inference API |
| qdrant.service | long-running | Vector database |
| raphael-rag.service | long-running | RAG API server |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector store) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

All services are accessible on the local network via the node's static IP (192.168.1.128).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single die. |
| **nvgpu** | NVIDIA GPU driver/kernel module for Jetson platforms, enabling CUDA compute on ARM64. |
| **MAXN** | Maximum Performance mode (mode 0) in NVIDIA's `nvpmodel` power management — highest clock speeds, maximum power draw. |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/EMC clocks to their maximum supported frequencies, eliminating dynamic scaling. |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for quantized large language models. |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Deep 4-bit eXtra-Small) that compresses model weights to ~4 bits per parameter, reducing memory usage significantly. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is grounded by fetching

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:47 PM EST.*
