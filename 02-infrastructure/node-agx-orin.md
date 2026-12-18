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

A future **vision-model** service is planned (on-demand state), with port and unit to be assigned via inventory variables.

### Loaded Model

The `llama-server` instance loads:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a two-shard GGUF model at UD-IQ4_XS quantization, served from `/opt/models/UD-IQ4_XS/`. The server binds to `0.0.0.0:8080` with a context window of **65,536 tokens**.

### Power & Performance Tuning

The node runs at maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU/GPU/EMC frequencies to their maximum values, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot unit, `After=multi-user.target`, `RemainAfterExit=yes`).

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | `nmcli` configures `eno1` as "Wired connection 1" (DHCP) |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA paths | `/etc/profile.d/cuda.sh` sets `PATH` and `LD_LIBRARY_PATH` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` created and enabled |
| Docker | Service started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook deploys the `llama-server` systemd unit for the Architect role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 |

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying the unit file to `/etc/systemd/system/llama-server.service`.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (OpenAI-compat) |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (`multi-user.target`) |
| `llama-server.service` | long-running | Boot (`network.target`) |
| `qdrant.service` | long-running | Boot |
| `raphael-rag.service` | long-running | Boot |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson modules (Automated GPU + eXperience) |
| **SoC** | System on a Chip — all computing components integrated onto a single package |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp for storing quantized models |
| **UD-IQ4_XS** | A quantization scheme (Unsloth Dynamic 4-bit Extra Small) that compresses model weights to ~4 bits per parameter |
| **RAG** | Retrieval-Augmented Generation — combining LLM inference with a vector-store lookup to ground responses in documents |
| **Qdrant** | An open-source vector similarity search engine used as the RAG backend |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and GPU programming model |
| **nvpmodel** | NVIDIA's power-mode management CLI for Jetson devices; mode 0 = MAXN (all cores active) |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/EMC clocks to maximum frequency for sustained performance |
| **MAXN** | Maximum Performance power mode on Jetson — enables all CPU cores and GPU at full clock |
| **EMC** | External Memory Controller — manages DRAM bandwidth on NVIDIA SoCs |
| **nmcli** | Network Manager Command Line Interface — used to configure network connections on Linux |
| **oneshot** | A systemd service type for tasks that run once and exit (e.g., clock locking at boot) |
| **Drift** | Discrepancy between defined intent (what should be running) and detected state (what is actually running) |
|

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:04 AM EST.*
