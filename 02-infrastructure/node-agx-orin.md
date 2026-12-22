# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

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

### Running Services

All three services are defined as `enabled` and detected as `running` — zero drift.

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

The loaded model on port 8080 is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, confirming the two-shard quantized model is active.

### Inference Configuration (Architect Role)

The `tune-agx-architect.yml` playbook configures `llama-server` for its Architect role with these key parameters:

| Parameter | Value |
|---|---|
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind address | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

The playbook also enforces **MAXN power mode** (`nvpmodel -m 0`) and locks CPU/GPU clocks via `jetson_clocks` before deploying the systemd unit, ensuring the Jetson operates at peak performance for inference workloads.

### Future Services

A **vision-model** service is planned (state: `on-demand`) but not yet deployed. Its port and unit are templated via inventory variables and excluded from drift calculations.

---

## Deployment & Wiring

### Baseline Setup (`setup-agx-orin.yml`)

The initial provisioning playbook configures the node from scratch:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Network** — Ethernet interface `eno1` configured via `nmcli` with DHCP (connection name: "Wired connection 1"), reserved through Pi-hole DHCP
3. **System packages** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
4. **CUDA environment** — `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
5. **Power management** — `nvpmodel -m 0` (MAXN mode) plus a `jetson-clocks.service` oneshot unit that locks clocks at boot
6. **[Docker](/glossary#docker)** — started and enabled

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `jetson-clocks.service` | oneshot | Lock clocks to max on boot |
| `llama-server.service` | long-running | CUDA inference (Qwen4-35B) |
| `qdrant.service` | long-running | Vector database |
| `raphael-rag.service` | long-running | RAG API server |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server | HTTP (OpenAI-compat) |
| 8002 | raphael-rag | HTTP |
| 6333 | qdrant | HTTP/gRPC |

### Playbooks

| Playbook | Role |
|---|---|
| `setup-agx-orin.yml` | Baseline OS + network + CUDA |
| `tune-agx-architect.yml` | Power mode + llama-server unit |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for quantized LLMs |
| **UD-IQ4_XS** | Ultra-Dense 4-bit quantization with extra-small block size — reduces model size while preserving quality |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and GPU programming model |
| **nvgpu** | NVIDIA GPU kernel driver module on Jetson/Linux |
| **MAXN** | Maximum Power mode on Jetson — unlocks all CPU cores and GPU clocks for peak performance |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/EMC frequencies to their maximum values |
| **nvpmodel** | NVIDIA power-model command — selects predefined power/performance profiles on Jetson |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents into an LLM prompt for grounded answers |
| **Qdrant** | Open-source vector database optimized for similarity search; stores embeddings for RAG |
| **Drift** | Discrepancy between defined intent (desired state) and detected reality (actual state) |
| **Tier-2 deep strategist** | Role designation for the node handling complex, multi-step reasoning tasks (as opposed to fast tactical responses) |
| **nmcli** | NetworkManager command-line interface — manages network connections on Linux |
| **oneshot** | Systemd service type for tasks that run once and exit (e.g., clock locking at boot) |
| **aarch64** | 64-bit ARM architecture — the instruction set used by the Jetson AGX Orin |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:37 AM EST.*
