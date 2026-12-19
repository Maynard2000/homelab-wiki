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

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split across two GGUF shards. The model file resides at:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binds to `0.0.0.0:8080` with a **65,536-token context window**, making it suitable for deep multi-step reasoning and long-document analysis.

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`, ensuring clocks are locked on every boot.
2. **Ansible playbook** (`tune-agx-architect.yml`) — re-applies `nvpmodel -m 0` and `jetson_clocks` during tuning runs, guaranteeing consistent performance even after manual intervention.

### CUDA Environment

CUDA paths are configured system-wide via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

This ensures all users and services can locate CUDA binaries and shared libraries without per-user configuration.

---

## Deployment & Wiring

### Network Configuration

The node uses **Wired connection 1** on interface `eno1` with DHCP (method4: auto). A Pi-hole DHCP reservation is expected for stable addressing. The connection is managed via `nmcli` and reloaded after any configuration change.

### Baseline Setup Playbook

The `setup-agx-orin.yml` playbook performs initial provisioning:

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for user `maynard` |
| Network | nmcli DHCP on `eno1`, reload on change |
| Packages | apt safe upgrade + curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA | `/etc/profile.d/cuda.sh` with PATH and LD_LIBRARY_PATH |
| Power | `nvpmodel -m 0` (MAXN mode) |
| Clocks | `jetson-clocks.service` systemd oneshot unit |
| Docker | Started and enabled |

### Architect Tuning Playbook

The `tune-agx-architect.yml` playbook deploys the production `llama-server` systemd unit:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080`
- **Context:** 65,536 tokens
- **Service user:** `maynard`
- **Unit path:** `/etc/systemd/system/llama-server.service`

The playbook also re-applies MAXN power mode and locked clocks before deploying the unit, ensuring the GPU is at full performance when inference begins.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (OpenAI-compatible) |

### Drift & Recovery

Since `profile_infra.yaml` reports the node as **unreachable** with `drift: present`, the defined services and roles represent the intended state. Once the node comes back online, discovery should confirm all three services running and the Qwen4-35B model loaded on port 8080. If drift persists, re-run `setup-agx-orin.yml` followed by `tune-agx-architect.yml` to reconcile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — a complete computer (CPU, GPU, memory controller, I/O) integrated into a single chip. |
| **GGUF** | A file format for storing large language models optimized for local inference with llama.cpp. |
| **UD-IQ4_XS** | A quantization scheme that compresses model weights to ~4-bit integers, drastically reducing memory usage with minimal quality loss. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant documents before generating a response, grounding answers in real data. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform for general-purpose GPU computing, enabling parallel workloads beyond graphics. |
| **nvgpu** | NVIDIA GPU kernel driver — the low-level driver exposing the Jetson's GPU to the OS. |
| **MAXN** | Maximum Performance power mode on Jetson devices — unlocks all CPU/GPU cores at highest clock speeds. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:06 PM EST.*
