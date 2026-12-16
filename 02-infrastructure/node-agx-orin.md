# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

Three services are defined and enabled on the node:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future on-demand service is planned:

| Service | Port | Unit | State |
|---|---|---|---|
| vision-model | *(TBD)* | *(TBD)* | on-demand |

### Loaded Model

The `llama-server` instance on port **8080** serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter Mixture-of-Experts model quantised to IQ4_XS format, split across two GGUF shards. The model path on disk is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to **MAXN** (mode 0), unlocking all CPU and GPU cores at full clock.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

A dedicated systemd unit (`jetson-clocks.service`) ensures `jetson_clocks` runs at every boot as a `oneshot` service with `RemainAfterExit=yes`.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

This playbook performs initial node configuration:

| Task | Detail |
|---|---|
| Passwordless sudo | Grants `maynard` user full NOPASSWD sudo |
| Network config | Sets `Wired connection 1` on `eno1` via DHCP (nmcli) |
| Package updates | `apt update` + safe upgrades |
| Baseline packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA environment | Writes `/etc/profile.d/cuda.sh` with PATH and LD_LIBRARY_PATH |
| Power mode | Runs `nvpmodel -m 0` (MAXN) |
| Clock lock service | Deploys and enables `jetson-clocks.service` |
| Docker | Ensures Docker daemon is started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook configures `llama-server` for the Architect (tier-2) role:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

The playbook first ensures MAXN power mode and locked clocks, then deploys a systemd unit file to `/etc/systemd/system/llama-server.service` with the description *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"*.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant vector store | HTTP |
| 8002 | raphael-rag API | HTTP |
| 8080 | llama-server (LLM inference) | HTTP |

### Drift & Reachability

The node is currently **unreachable** at discovery time (`status.detected: unreachable`). All three services show `detected: []` in `profile_infra.yaml`, meaning no live state was observed during the last discovery run. The defined intent (all three services enabled) remains the authoritative configuration. Once the node comes back online, a discovery refresh should reconcile detected state with defined state and clear the drift flag.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — a complete computer (CPU, GPU, memory controller, I/O) integrated onto a single chip. |
| **GPU** | Graphics Processing Unit — a processor optimised for parallel math, widely used for AI inference. |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before answering, improving factual accuracy. |
| **GGUF** | A binary file format for storing llama.cpp models; supports quantisation and memory-mapped loading. |
| **IQ4_XS** | A quantisation scheme (4-bit, extra-small) that compresses model weights to reduce memory usage with modest quality loss. |
| **MoE** | Mixture of Experts — an architecture where only a subset of model parameters ("experts") activate per token, giving large capacity at lower compute cost. |
| **MAXN** | NVIDIA Jetson power mode 0 — maximum performance, all cores active at full clock. |
| **`nvpmodel`** | NVIDIA command-line tool to switch Jetson power modes. |
| **`jetson_clocks`** | NVIDIA utility that locks CPU/G

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:12 PM EST.*
