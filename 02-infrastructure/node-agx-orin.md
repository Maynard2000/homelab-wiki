# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — **Qdrant** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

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

---

## Configuration & Components

### Services

Three systemd services are defined and enabled on `agx-orin`:

| Service | Port | Unit File | State |
|---|---|---|---|
| Qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand state) but not yet provisioned.

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to 4-bit using the UD-IQ4_XS scheme. The model is split into two GGUF shards:

- `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf`

Model path: `/opt/models/UD-IQ4_XS/`
Binary path: `/opt/llama.cpp/build/bin/llama-server`

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **nvpmodel -m 0** — sets MAXN power mode (all CPU/GPU cores active)
- **jetson_clocks** — locks CPU, GPU, and memory clocks to maximum frequency

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Network Configuration

The baseline setup playbook (`setup-agx-orin.yml`) configures:

- **Ethernet interface:** `eno1` via NetworkManager connection "Wired connection 1"
- **DHCP reservation:** managed by Pi-hole; the node uses DHCP (no static IP set locally)
- **Passwordless sudo:** user `maynard` granted full NOPASSWD sudo

### CUDA Environment

A profile script at `/etc/profile.d/cuda.sh` exports:

```
PATH=/usr/local/cuda/bin
LD_LIBRARY_PATH=/usr/local/cuda/lib64
```

This ensures all shells and systemd services can locate CUDA binaries and shared libraries.

### llama-server systemd Unit

The `tune-agx-architect.yml` playbook deploys the unit file to `/etc/systemd/system/llama-server.service` with these key parameters:

| Parameter | Value |
|---|---|
| Bind host | `0.0.0.0` |
| Bind port | `8080` |
| Context size | 65536 tokens |
| Service user | `maynard` |
| Model | Qwen4-35B-A3B-UD-IQ4_XS shard 1 |

The unit starts after `network.target` and runs the llama.cpp CUDA inference server.

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline: sudo, network, apt, CUDA, power, Docker |
| `tune-agx-architect.yml` | Power lock + llama-server unit for Architect role |

Both playbooks target `hosts: agx-orin` with `become: true`.

### Baseline Packages

Installed via apt during setup: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`. Docker is enabled and started as a systemd service.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance embedded Jetson modules |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; lower power than x86 but increasingly capable |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **Docker** | Container platform that packages applications with their dependencies into isolated units |
| **GGUF** | File format for storing llama.cpp models; supports quantized weights and metadata |
| **GPU** | Graphics Processing Unit — massively parallel processor ideal for AI inference workloads |
| **IQ4_XS** | A specific quantization scheme (importance-matrix 4-bit extra-small) reducing model size |
| **LLM** | Large Language Model — neural network trained on text, capable of generation and reasoning |
| **MAXN** | Maximum Power Now — Jetson power mode enabling all CPU/GPU cores at full clock |
| **nvpmodel** | NVIDIA command-line tool to select Jetson power modes |
| **Orin** | NVIDIA SoC (System-on-Chip) combining CPU, GPU, and accelerators on one die |
| **Qdrant** | Open-source vector similarity search engine used for RAG retrieval |
| **RAG** | Retrieval-Augmented Generation — pattern where an LLM queries a knowledge base before answering |
| **SoC** | System-on-Chip — all major computing components integrated onto a single circuit board |
| **systemd** | Init system and service manager for Linux; manages startup, dependencies, and restarts |
| **UD-IQ4_XS** | "Unsloth Dynamic 4-bit Importance Quantization Extra Small" — aggressive quantization preserving quality |
| **jetson_clocks** | NVIDIA utility that

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:32 AM EST.*
