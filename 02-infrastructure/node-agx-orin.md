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

| Service | Port | Unit File | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand state) but not yet provisioned.

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter model quantized to UD-IQ4_XS format, split across two GGUF shards. The model path on disk is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binary lives at `/opt/llama.cpp/build/bin/llama-server` and binds to `0.0.0.0:8080` with a **65,536-token context window**, making it suitable for long-context reasoning and multi-step architectural planning.

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins all clocks to their maximum supported frequencies, preventing dynamic throttling.

A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

This playbook performs initial node configuration:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** configured on interface `eno1` ("Wired connection 1") with DHCP (auto method) for Pi-hole DNS reservation
- **Package installs**: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH and `/usr/local/cuda/lib64` to LD_LIBRARY_PATH)
- **Power mode** set to MAXN (`nvpmodel -m 0`)
- **`jetson-clocks.service`** deployed and enabled for boot-time clock locking
- **Docker** started and enabled

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook configures `llama-server` for the Architect role:

- Sets power mode and locks clocks (idempotent)
- Deploys the `llama-server.service` systemd unit with the full model path, context size, and bind address

### Key Ports

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (OpenAI-compatible) |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector database |
| `raphael-rag.service` | long-running | RAG retrieval API |
| `jetson-clocks.service` | oneshot | Boot-time clock lock |

### Connectivity Notes

The node is currently **unreachable** at discovery time (`drift: present`). When online, it exposes all three services on the LAN. The `llama-server` binds to `0.0.0.0`, making it accessible from any host on the network — typically consumed by the tier-1 node or the raphael orchestrator for deep-reasoning requests.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents (retrieved from a vector store) into an LLM's context to ground its answers in factual data. |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized LLM weights, used by llama.cpp. |
| **UD-IQ4_XS** | A specific quantization scheme (Ultra-Dequantized, 4-bit, Extra-Small) that compresses model weights to ~4 bits per parameter while preserving quality. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single die. |
| **MAXN** | Maximum Power/NVIDIA mode 0 — the highest performance power state on Jetson devices, unlocking all available compute resources. |
| **nvpmodel** | NVIDIA Power Model — a Jetson CLI tool for selecting power/clock configurations. |
| **jetson_clocks** | A Jetson utility that locks all CPU, GPU, and memory clocks to their maximum frequencies for deterministic performance. |
| **aarch64** | ARM 64-bit architecture — the instruction set used by the Jetson AGX Orin's CPU. |
| **nvgpu** | NVIDIA GPU driver module for Tegra/SoC platforms (as opposed to discrete PCIe GPUs). |
| **Drift**

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:33 PM EST.*
