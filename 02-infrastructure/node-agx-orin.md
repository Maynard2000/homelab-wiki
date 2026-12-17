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

### Inference Model

The `llama-server` service loads the model:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a **quantized** (IQ4_XS) variant of Qwen4-35B-A3B, split across two GGUF shards. The model path on disk is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The binary lives at `/opt/llama.cpp/build/bin/llama-server` and binds to `0.0.0.0:8080` with a context size of **65,536 tokens**.

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking.

These are applied both at baseline setup and re-asserted by the `tune-agx-architect.yml` playbook before each inference tuning pass.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | Inference tuning, llama-server unit deploy |

#### `setup-agx-orin.yml` — Baseline Configuration

This playbook performs initial provisioning:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
- **Ethernet** (`eno1`, connection name "Wired connection 1") configured for DHCP with a Pi-hole reservation.
- **System packages** installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH and lib64 to `LD_LIBRARY_PATH`).
- **Power mode** set to MAXN (`nvpmodel -m 0`).
- **`jetson-clocks.service`** created as a oneshot systemd unit to lock clocks on every boot (`RemainAfterExit=yes`, `WantedBy=multi-user.target`).
- **Docker** service started and enabled.

#### `tune-agx-architect.yml` — Architect Role Tuning

This playbook configures the node specifically for the tier-2 deep strategist role:

- Re-applies **MAXN power mode** and `jetson_clocks` (idempotent).
- Deploys the **llama-server systemd unit** to `/etc/systemd/system/llama-server.service` with the Architect-specific description and configuration (bind `0.0.0.0:8080`, context 65536, model path as above).

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant (vector DB) | HTTP |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (inference) | HTTP |

### Systemd Units Summary

| Unit file | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (`multi-user.target`) |
| `llama-server.service` | long-running | Boot / manual |
| `qdrant.service` | long-running | Boot / manual |
| `raphael-rag.service` | long-running | Boot / manual |

### Drift & Reconciliation

The node is currently **unreachable** at discovery time (`detected: []` for both roles and services). The `profile_infra.yaml` marks `drift: present`, meaning the defined intent (three services, two roles) does not match observed reality. Once the node comes back online, a discovery pass should confirm all three services are running and the Qwen4-35B model is loaded on port 8080.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — a single chip integrating CPU, GPU, memory controller, and I/O |
| **GPU** | Graphics Processing Unit — a processor optimized for parallel math, used here for AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents to an LLM before generating a response |
| **LLM** | Large Language Model — a neural network trained on text, capable of generation and reasoning |
| **GGUF** | A file format for storing quantized model weights, used by llama.cpp |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that reduces model size at some quality cost |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and API for GPU general-purpose computing |
| **systemd** |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:50 PM EST.*
