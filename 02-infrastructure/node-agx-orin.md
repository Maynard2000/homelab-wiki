# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time, so detected roles and services are empty. The defined intent remains authoritative.

---

## Configuration & Components

### Services & Ports

Three services are defined and enabled on `agx-orin`:

| Service | Port | Systemd Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector DB for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference |

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### Loaded Model

The `llama-server` instance serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter Mixture-of-Experts model (Qwen4-35B-A3B) quantised to IQ4_XS format, split across two GGUF shards. It runs at **65 536-token context** via the `tune-agx-architect.yml` playbook.

### Key Paths & Variables

| Item | Value |
|---|---|
| Service user | `maynard` |
| llama binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind address | `0.0.0.0:8080` |
| Context size | `65536` |

---

## Deployment & Wiring

### Baseline Setup (`setup-agx-orin.yml`)

The Ansible playbook `setup-agx-orin.yml` provisions the node from a fresh state:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
2. **Static network** — configures "Wired connection 1" on interface `eno1` via DHCP (reserved through Pi-hole) using `nmcli`.
3. **System packages** — installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
4. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
5. **Power mode** — sets `nvpmodel -m 0` (MAXN) and creates a `jetson-clocks.service` oneshot unit that locks CPU/GPU clocks to maximum on every boot.
6. **Docker** — ensures the Docker daemon is started and enabled.

### Architect Tuning (`tune-agx-architect.yml`)

The `tune-agx-architect.yml` playbook reconfigures `llama-server` specifically for the Architect (tier-2 deep strategist) role:

1. **Power & clocks** — re-applies `nvpmodel -m 0` and `jetson_clocks` to guarantee maximum throughput.
2. **Systemd unit** — deploys a custom `llama-server.service` unit file to `/etc/systemd/system/` with the model path, bind address, port, and context size baked in. The unit description reads: *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"*.

### Network & Connectivity

| Aspect | Detail |
|---|---|
| Interface | `eno1` (Wired connection 1) |
| IP assignment | DHCP via Pi-hole reservation |
| SSH | Standard port (from inventory) |
| Inference bind | `0.0.0.0:8080` (all interfaces) |

### Drift & Registration

The node is currently marked `registered: false` in `profile_infra.yaml` and reports `detected: unreachable`. This means discovery scans cannot confirm live state. The **defined** intent (all three services enabled, Qwen4-35B loaded) remains the authoritative source until the node comes back online and a fresh discovery pass clears the drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — a complete computer (CPU, GPU, memory controller, I/O) integrated onto a single circuit board package. |
| **GPU** | Graphics Processing Unit — a specialised processor optimised for parallel math, now widely used for AI inference and training. |
| **nvgpu** | NVIDIA GPU kernel driver namespace on Jetson devices; the Linux driver stack exposing the Orin GPU. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents (retrieved from a vector store) alongside the user's prompt, improving factual accuracy. |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp to store quantised model weights in a single (or sharded) file. |
| **IQ4_XS** | A specific quantisation scheme (4-bit, extra-small) that compresses model weights to reduce memory usage with modest quality loss. |
| **MoE** | Mixture of Experts — an architecture where only a subset of the model's parameters ("experts") are activated per token, giving large capacity at lower compute cost. |
| **MAXN** | Maximum Performance power mode on Jetson (`nvpmodel -m 0`), unlocking all CPU cores and GPU clocks at full speed. |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages boot processes and background services via unit

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:10 AM EST.*
