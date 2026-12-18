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
| llama-server | 8080 | `llama-server.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| qdrant | 6333 | `qdrant.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD) to support the vision-inference role.

### Inference Model

The `llama-server` instance loads:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter model with 3B active parameters (Mixture-of-Experts architecture), quantized to UD-IQ4_XS format and split across two GGUF shards. The server binds to `0.0.0.0:8080` with a **65,536-token context window**, making it suitable for long-document reasoning and multi-step planning tasks.

### RAG Stack

- **Qdrant** (port 6333) — vector similarity search engine for embedding storage and retrieval.
- **raphael-rag** (port 8002) — API layer that orchestrates retrieval-augmented generation, feeding context from Qdrant into the inference pipeline.

Together these form a self-contained knowledge-retrieval backend that the tier-1 node and other clients can query.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

This playbook performs initial node configuration:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Network** — configures `Wired connection 1` on interface `eno1` via `nmcli` for Pi-hole DHCP reservation
- **Packages** — installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
- **Power mode** — sets `nvpmodel -m 0` (MAXN) for maximum performance
- **Clock locking** — creates `jetson-clocks.service` (oneshot, `After=multi-user.target`) to run `jetson_clocks` at boot
- **Docker** — ensures Docker daemon is started and enabled

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook configures `llama-server` for the Architect (tier-2) role:

- **Power** — re-applies `nvpmodel -m 0` and `jetson_clocks` to guarantee max clocks
- **Systemd unit** — deploys `/etc/systemd/system/llama-server.service` with:
  - Binary: `/opt/llama.cpp/build/bin/llama-server`
  - Model: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
  - Bind: `0.0.0.0:8080`
  - Context size: `65536`
  - Service user: `maynard`

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (inference API) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector store) | HTTP/gRPC |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `llama-server.service` | long-running | CUDA inference server |
| `raphael-rag.service` | long-running | RAG orchestration API |
| `qdrant.service` | long-running | Vector database |
| `jetson-clocks.service` | oneshot | Lock CPU/GPU clocks at boot |

### Drift & Recovery

The node currently reports `drift: present` with `detected: unreachable`. When the node comes back online, discovery will re-populate the `detected` roles and services. The RAG hits confirm that when reachable, all three services (qdrant, raphael-rag, llama-server) are expected to be **running** with the Qwen4-35B model loaded on port 8080.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents/embeddings into an LLM prompt to ground responses in factual data. |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized LLM weights, used by llama.cpp. |
| **UD-IQ4_XS** | A quantization scheme (Unsloth Dynamic 4-bit, Extra Small) that compresses model weights to ~4 bits per parameter for reduced memory usage. |
| **MoE** | Mixture-of-Experts — an architecture where only a subset of parameters ("experts") are active per token, allowing large total parameter counts with lower compute per inference. |
| **nvgpu** | NVIDIA GPU kernel driver interface on Jetson platforms. |
| **MAXN** | Maximum Performance power mode on Jetson (`nvpmodel -m 0`), unlocking all CPU cores and GPU clocks. |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to their maximum

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:01 PM EST.*
