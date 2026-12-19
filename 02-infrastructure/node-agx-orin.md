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

The `llama-server` service loads:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter model with 3B active parameters (Mixture-of-Experts style), quantized to UD-IQ4_XS format and split across two GGUF shards. The model path on disk is `/opt/models/UD-IQ4_XS/`, and the binary lives at `/opt/llama.cpp/build/bin/llama-server`.

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

A dedicated systemd unit (`jetson-clocks.service`) ensures `jetson_clocks` runs on every boot as a oneshot service after `multi-user.target`.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | Deploy llama-server unit for Architect role |

**`setup-agx-orin.yml`** performs initial provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up `Wired connection 1` (interface `eno1`) via `nmcli` for DHCP reservation with Pi-hole
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment variables in `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH and `/usr/local/cuda/lib64` to LD_LIBRARY_PATH)
- Sets MAXN power mode and creates the `jetson-clocks.service` boot unit
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** deploys the inference workload:

- Re-applies `nvpmodel -m 0` and `jetson_clocks`
- Writes the `llama-server.service` systemd unit to `/etc/systemd/system/`
- Binds to `0.0.0.0:8080` with 65,536-token context size
- Runs as user `maynard`

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant vector DB | HTTP |
| 8002 | raphael-rag API | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `qdrant.service` | standard | boot (enabled) |
| `raphael-rag.service` | standard | boot (enabled) |
| `llama-server.service` | standard | boot (enabled) |
| `jetson-clocks.service` | oneshot | multi-user.target |

### Network

The node uses interface `eno1` with DHCP (managed by NetworkManager via `nmcli`). A DHCP reservation in Pi-hole ensures a stable IP assignment. SSH access uses the standard port defined in inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-end Jetson module with a powerful GPU designed for edge AI and robotics workloads |
| **aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant context before generating answers |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline |
| **GGUF** | A model file format used by llama.cpp; supports quantized models and multi-shard splits |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit eXtra-Small) that compresses model weights to reduce memory usage |
| **MoE** | Mixture-of-Experts — a model architecture where only a subset of parameters ("experts") activate per token, giving large capacity with lower compute cost |
| **nvpmodel** | NVIDIA's command-line tool for setting power modes on Jetson devices (mode 0 = MAXN = maximum performance) |
| **jetson_clocks** | A Jetson utility that locks all CPU/GPU/memory clocks to maximum frequency, disabling dynamic scaling |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **nmcli** | Command-line interface for NetworkManager, used to configure network connections on Linux |
| **systemd** | The init system and service manager on modern Linux; manages boot processes and running services |
| **oneshot** | A systemd service type that runs a single command to completion rather than a long-running daemon |
| **Drift** | A mismatch between defined intent (what

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:34 AM EST.*
