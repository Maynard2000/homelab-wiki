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

| Service | Port | Unit File | State |
|---|---|---|---|
| qdrant | 6333 | qdrant.service | enabled / running |
| raphael-rag | 8002 | raphael-rag.service | enabled / running |
| llama-server | 8080 | llama-server.service | enabled / running |

A fourth service, **vision-model**, is planned as a future on-demand unit but is not yet deployed.

### Loaded Model

The `llama-server` instance serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model file (split across two shards) quantised using the UD-IQ4_XS method. The model path on disk is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

### Network Configuration

The node is configured with a static IP via NetworkManager:

| Setting | Value |
|---|---|
| Static IP | 192.168.1.128/24 |
| Gateway | 192.168.1.1 |
| DNS servers | 192.168.1.2, 1.1.1.1 |
| Interface | eno1 ("Wired connection 1") |

### Power & Performance Tuning

The Jetson is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures clocks are re-applied on every boot after `multi-user.target`.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node setup:

- Configures passwordless sudo for the `maynard` user
- Sets static IPv4 via `nmcli` on interface `eno1`
- Updates apt cache and applies safe upgrades
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment variables in `/etc/profile.d/cuda.sh`
- Sets Jetson power mode to MAXN
- Creates and enables `jetson-clocks.service` for persistent clock locking
- Ensures Docker is started and enabled

**2. `tune-agx-architect.yml` — Inference Role Tuning**

This playbook configures `llama-server` for the Architect (tier-2 deep strategist) role:

| Variable | Value |
|---|---|
| service_user | maynard |
| llama_bin | /opt/llama.cpp/build/bin/llama-server |
| model_path | /opt/models/UD-IQ4_XS/…gguf |
| bind_host | 0.0.0.0 |
| bind_port | 8080 |
| ctx_size | 65536 |

It re-applies MAXN power mode and locked clocks, then deploys the `llama-server.service` systemd unit with the full inference configuration.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (OpenAI-compat) |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| jetson-clocks.service | oneshot | Lock CPU/GPU clocks at boot |
| llama-server.service | long-running | CUDA inference server |
| qdrant.service | long-running | Vector database |
| raphael-rag.service | long-running | RAG retrieval API |

### Drift Status

The node reports **zero drift** — defined state, detected state, and future state all align at `active`. The loaded model on port 8080 matches the expected Qwen4-35B-A3B GGUF file exactly.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC module targeting edge AI and robotics workloads |
| **aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU |
| **SoC** | System on a Chip — all core computing components integrated onto a single package |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface for Jetson platforms |
| **GGUF** | A binary model file format used by llama.cpp for storing quantised LLM weights |
| **UD-IQ4_XS** | A quantisation scheme (Ultra-Dense 4-bit Extra Small) that compresses model weights for lower memory use |
| **ctx_size** | Context size — the maximum number of tokens the model can consider in a single prompt |
| **MAXN** | Maximum Performance mode on Jetson devices; unlocks all CPU/GPU cores at full clock |
| **jetson_clocks** | NVIDIA utility that pins CPU, GPU, and memory clocks to their maximum frequency |
| **nvpmodel** | NVIDIA command-line tool for switching Jetson power modes |
| **RAG** | Retrieval-Augmented Generation — combining LLM inference with external knowledge retrieval |
| **Qdrant** | An open-source vector similarity search engine used for storing and querying embeddings |
| **nmcli** | Command-line interface

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:40 AM EST.*
