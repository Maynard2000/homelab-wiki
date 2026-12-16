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

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF quantized model (UD-IQ4_XS quantization, split across two shards). The model path on disk is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full clock.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures clocks are re-locked on every boot after `multi-user.target`.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | llama-server unit + model tuning |

#### `setup-agx-orin.yml` — Baseline Provisioning

This playbook performs initial node configuration:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
- **Ethernet** (`eno1`) configured via `nmcli` with DHCP (auto), named "Wired connection 1" for Pi-hole DHCP reservation.
- **Package install**: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
- **CUDA environment**: `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
- **Power mode**: `nvpmodel -m 0` (MAXN) + `jetson-clocks.service` oneshot unit.
- **Docker**: ensured started and enabled.

#### `tune-agx-architect.yml` — Inference Tuning

This playbook configures the llama-server for the Architect (tier-2) role:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

Tasks:
1. Ensures MAXN power mode and locked clocks (`nvpmodel -m 0`, `jetson_clocks`).
2. Deploys the `llama-server.service` systemd unit with the full CUDA inference configuration.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

### Systemd Units Summary

| Unit | Type | Trigger |
|---|---|---|
| `qdrant.service` | long-running | boot |
| `raphael-rag.service` | long-running | boot |
| `llama-server.service` | long-running | boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

### Drift & Reachability

The node is currently **unreachable** at discovery time (`detected: unreachable`). All detected roles and services are empty in the latest snapshot. The defined intent (three services, two roles) remains the authoritative configuration. Once the node comes back online, discovery should confirm alignment with the defined state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — a complete computer (CPU, GPU, memory controller, I/O) integrated onto a single chip. |
| **GPU** | Graphics Processing Unit — a processor optimized for parallel math, repurposed for AI inference. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and API for general-purpose GPU computing. |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized language models used by llama.cpp. |
| **UD-IQ4_XS** | Ultra-Dense 4-bit quantization, Extra Small — a compression scheme reducing model size while retaining quality. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents (from a vector DB) into an LLM prompt to ground answers. |
| **Qdrant** | An open-source vector database optimized for fast similarity search over embeddings. |
| **Context (ctx_size)** | The maximum number of tokens (word-pieces) the model can "see" at once;

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:08 PM EST.*
