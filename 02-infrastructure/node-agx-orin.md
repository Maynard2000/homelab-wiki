# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — **Qdrant** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

Three systemd services are defined and currently detected as running:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | qdrant.service | enabled / running |
| raphael-rag | 8002 | raphael-rag.service | enabled / running |
| llama-server | 8080 | llama-server.service | enabled / running |

A future **vision-model** service is planned (on-demand, port/unit TBD in inventory).

### Loaded Model

The `llama-server` instance is serving:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a two-shard GGUF model at UD-IQ4_XS quantization, configured for 65,536-token context. The model path on disk is `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`, ensuring clocks stay locked across reboots.
2. **Ansible playbook** (`tune-agx-architect.yml`) — re-applies `nvpmodel -m 0` and `jetson_clocks` whenever the architect tuning playbook is run.

### CUDA Environment

CUDA paths are configured via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

---

## Deployment & Wiring

### Network Configuration

The node uses a static **Wired connection 1** on interface `eno1`, configured via NetworkManager (`nmcli`). DHCP is used for address assignment, with a **Pi-hole DHCP reservation** ensuring a consistent IP. The setup playbook reloads the connection if changes are detected.

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The initial provisioning playbook performs:

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | nmcli wired config on `eno1` |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA paths | `/etc/profile.d/cuda.sh` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` systemd oneshot |
| Docker | started and enabled |

### Architect Tuning Playbook (`tune-agx-architect.yml`)

This playbook configures `llama-server` for the Architect role:

| Variable | Value |
|---|---|
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |
| `service_user` | `maynard` |

The playbook deploys a systemd unit to `/etc/systemd/system/llama-server.service` with `After=network.target`, then re-applies MAXN power mode and locked clocks.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector DB (RAG store) |
| 8002 | raphael-rag | RAG API server |
| 8080 | llama-server | LLM inference (Qwen4-35B) |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant context before generating a response, improving factual accuracy. |
| **GGUF** | A file format for storing quantized large language models, optimized for use with llama.cpp. |
| **UD-IQ4_XS** | An ultra-dense 4-bit quantization scheme that compresses model weights to reduce memory usage while preserving quality. |
| **MAXN** | NVIDIA Jetson's maximum-performance power mode (mode 0), unlocking all CPU/GPU cores at full clock speed. |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single die. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and programming model for GPU-accelerated computing. |
| **nvgpu** | NVIDIA's kernel-mode GPU driver, used here as the accelerator backend for CUDA workloads. |
| **nmcli** | NetworkManager command-line interface — used to configure network connections on Linux. |
| **oneshot** | A systemd service type that runs a single command to completion rather than a long-running daemon. |
| **Drift** | The difference between defined intent (what should be running) and detected reality (what is actually running). Zero drift means perfect alignment. |
| **Tier-2 deep strategist** | The homelab's role for a node handling complex, multi-step

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:16 PM EST.*
