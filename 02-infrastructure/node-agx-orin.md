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

### Services

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned on-demand but not yet provisioned.

### Loaded Model

The `llama-server` instance runs:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter Mixture-of-Experts model (Qwen4-35B-A3B) quantised to IQ4_XS format, split across two GGUF shards. It is served at **65 536 tokens** of context — far exceeding the tier-1 node's capacity — enabling deep multi-step reasoning and long-document analysis.

### Power & Clock Configuration

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and `jetson_clocks` to ensure the Orin GPU and CPU run at maximum frequency. A dedicated `jetson-clocks.service` systemd unit applies clock locks on every boot:

```ini
[Unit]
Description=Lock Jetson AGX Orin clocks to maximum performance
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/usr/bin/jetson_clocks
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

### CUDA Environment

CUDA paths are configured globally via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

This ensures all shells and services can locate CUDA binaries and shared libraries without per-user configuration.

---

## Deployment & Wiring

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The initial provisioning playbook performs these steps in order:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Ethernet configuration** — sets `Wired connection 1` on interface `eno1` to DHCP (auto) for Pi-hole DNS reservation
3. **System updates** — `apt update` + safe upgrades
4. **Baseline packages** — installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
5. **CUDA PATH** — writes `/etc/profile.d/cuda.sh`
6. **Power mode** — sets `nvpmodel -m 0` (MAXN)
7. **Clock lock service** — deploys and enables `jetson-clocks.service`
8. **Docker** — ensures Docker daemon is started and enabled

### Architect Tuning Playbook (`tune-agx-architect.yml`)

This playbook reconfigures `llama-server` specifically for the Architect (tier-2 deep strategist) role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind address | `0.0.0.0:8080` |
| Context size | `65536` |

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying the updated systemd unit, ensuring the hardware is at peak performance when inference begins.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP/gRPC |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

### Drift & Reachability

The node is currently **unreachable** at discovery time (`detected: unreachable`). This means:

- No live role or service detection is occurring
- The `profile_infra.yaml` drift flag is set to `present`
- The defined intent (three services, two roles) remains the authoritative source until the node comes back online

When the node reconnects, discovery should confirm all three services running and both defined roles active, clearing the drift flag.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — a complete computer (CPU, GPU, memory controller, I/O) integrated into a single chip. The Jetson AGX Orin is an SoC designed for embedded AI workloads. |
| **GPU** | Graphics Processing Unit — a specialised processor optimised for parallel math, now widely used for AI inference and training. |
| **nvgpu** | NVIDIA GPU — the kernel driver/module that exposes NVIDIA's GPU hardware to the OS for compute tasks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector store before generating a response, improving factual accuracy. |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp to store quantised model weights in a single (or sharded) file. |
| **IQ4_XS** | A quantisation scheme (importance-matrix quantisation, 4-bit extra-small) that compresses model weights to ~4 bits per

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:20 AM EST.*
