# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves the homelab as the **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag [API](/glossary#api) — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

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

Three systemd services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

A future **vision-model** service is planned (on-demand, port/unit TBD in inventory).

### LLM Inference — llama-server

The `llama-server` binary lives at `/opt/llama.cpp/build/bin/llama-server` and loads the model from:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

Key runtime parameters (from `tune-agx-architect.yml`):

| Parameter | Value |
|---|---|
| Bind host | `0.0.0.0` |
| Bind port | `8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |
| Power mode | MAXN (mode 0) |
| Clock lock | `jetson_clocks` |

The systemd unit is deployed by the `tune-agx-architect.yml` playbook and described as *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"*, starting after `network.target`.

### Power & Performance Tuning

The node runs at **maximum performance** through two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN, unlocking all CPU and GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`, `WantedBy=multi-user.target`) and re-applied by the tuning playbook.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** configured on `eno1` (connection name "Wired connection 1") with DHCP, reserved via Pi-hole
- **CUDA environment** exported in `/etc/profile.d/cuda.sh` (`PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`)
- **Baseline packages**: curl, git, htop, tmux, cmake, build-essential, python3-venv
- **[Docker](/glossary#docker)** started and enabled
- **Safe apt upgrades** applied on first run

---

## Deployment & Wiring

### Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, packages, CUDA, power) |
| `tune-agx-architect.yml` | Deploy llama-server unit, lock clocks, set model params |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation).

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | enabled at boot |
| `raphael-rag.service` | long-running | enabled at boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

### Drift Monitoring

`profile_infra.yaml` tracks defined vs. detected state. All three services are defined as `enabled` and detected as `running` — **drift: none**. The loaded model is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all core computing components integrated onto a single circuit board/chip |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized LLM weights used by llama.cpp |
| **UD-IQ4_XS** | A specific quantization scheme (Ultra-Dense 4-bit, Extra Small) that compresses model weights to reduce memory usage |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents from a vector store into an LLM's context to improve accuracy |
| **Qdrant** | An open-source vector database optimized for storing and searching embeddings |
| **nvpmodel** | NVIDIA's power management CLI tool for setting Jetson power modes (mode 0 = MAXN = maximum performance) |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum frequency, disabling dynamic scaling |
| **MAXN** | Maximum Performance mode (nvpmodel mode 0) — all cores and GPU at full clock speed |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start |
| **oneshot** | A systemd service type for tasks that run once and exit

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:09 PM EST.*
