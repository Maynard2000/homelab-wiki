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

A future **vision-model** service is planned (on-demand state) but not yet provisioned.

### Loaded Model

The `llama-server` instance runs:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a quantized GGUF model split across two shards, served at port **8080** with a **65 536-token** context window. The model path on disk is `/opt/models/UD-IQ4_XS/`.

### Power & Clock Configuration

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clock-locked with `jetson_clocks`. A dedicated systemd unit (`jetson-clocks.service`) ensures maximum performance clocks are reapplied on every boot.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for user `maynard` |
| Network | Static DHCP reservation via `nmcli` on `eno1` |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power | `nvpmodel -m 0` + `jetson-clocks.service` |
| Docker | Enabled and started |

**2. `tune-agx-architect.yml` — Inference Tuning**

| Task | Detail |
|---|---|
| Power lock | `nvpmodel -m 0` + `jetson_clocks` (idempotent) |
| Systemd unit | Deploys `llama-server.service` to `/etc/systemd/system/` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context | 65 536 tokens |
| Service user | `maynard` |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP/gRPC |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `qdrant.service` | enabled | boot |
| `raphael-rag.service` | enabled | boot |
| `llama-server.service` | enabled | boot |
| `jetson-clocks.service` | oneshot | multi-user.target |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all CPU, GPU, and I/O integrated into one package |
| **GPU** | Graphics Processing Unit — parallel processor used for AI inference |
| **nvgpu** | NVIDIA GPU kernel driver (Jetson-specific) |
| **ARM64 / aarch64** | 64-bit ARM processor architecture (vs. x86_64 on desktops) |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU acceleration |
| **GGUF** | File format for llama.cpp models (quantized weights + metadata) |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with vector-searched knowledge |
| **Qdrant** | Open-source vector database used for semantic search |
| **llama-server** | HTTP server from llama.cpp that serves GGUF models via an OpenAI-compatible API |
| **nvpmodel** | NVIDIA Jetson utility to switch power/performance modes |
| **jetson_clocks** | Jetson utility that locks CPU/GPU/EMC clocks to maximum frequency |
| **MAXN** | Maximum performance power mode (mode 0) on Jetson devices |
| **systemd** | Init system and service manager on Linux |
| **nmcli** | Command-line tool for NetworkManager (network configuration) |
| **Docker** | Container runtime for packaging and running applications in containers |
| **Drift** | Mismatch between defined intent (IaC) and detected reality (live state) |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **Tier-1 / Tier-2** | Homelab inference hierarchy: tier-1 = fast/small model, tier-2 = deep/large model |
| **Context window** | Maximum number of tokens (words/fragments) a model can process at once |
| **Quantization** | Reducing model precision (e.g., to IQ4_XS) to fit larger models in limited memory |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:57 AM EST.*
