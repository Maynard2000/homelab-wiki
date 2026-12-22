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

Three systemd-managed services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | llama-server.service | running |
| raphael-rag | 8002 | raphael-rag.service | running |
| qdrant | 6333 | qdrant.service | running |

The **llama-server** is the primary inference endpoint. It loads the model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` from `/opt/models/UD-IQ4_XS/` and binds to `0.0.0.0:8080`. The **raphael-rag** API on port 8002 provides the knowledge-retrieval layer, backed by **Qdrant** on port 6333 for vector similarity search.

### Power & Clock Configuration

The Jetson is locked to maximum performance via two mechanisms:

1. **[nvpmodel](/glossary#nvpmodel) mode 0 ([MAXN](/glossary#maxn))** — sets the [SoC](/glossary#soc) power profile to maximum clock speeds across CPU and [GPU](/glossary#gpu).
2. **[jetson_clocks](/glossary#jetson-clocks)** — locks all clock frequencies to their maximum values, preventing dynamic downclocking.

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clocks are re-locked on every boot after `multi-user.target`.

### CUDA Environment

CUDA paths are configured globally via `/etc/profile.d/cuda.sh`:

```
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

This makes `nvcc` and CUDA runtime libraries available to all users and services without per-unit environment overrides.

### Baseline Packages

The setup playbook installs: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, and `python3-venv` — covering CLI tooling, build dependencies for llama.cpp compilation, and Python virtual environments for the RAG stack.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**`setup-agx-orin.yml`** — Baseline provisioning:

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | `eno1` via nmcli, DHCP (Pi-hole reservation) |
| System updates | `apt upgrade: safe`, cache valid 3600s |
| CUDA paths | `/etc/profile.d/cuda.sh` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` oneshot |
| Docker | Started and enabled |

**`tune-agx-architect.yml`** — Inference tuning:

| Variable | Value |
|---|---|
| service_user | `maynard` |
| llama_bin | `/opt/llama.cpp/build/bin/llama-server` |
| model_path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| bind | `0.0.0.0:8080` |
| ctx_size | `65536` |

This playbook re-applies MAXN power mode, locks clocks, and deploys the `llama-server.service` systemd unit configured for the Architect role with the full 65K context window.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference API (OpenAI-compat) |
| 8002 | raphael-rag | RAG knowledge retrieval API |
| 6333 | qdrant | Vector database |

### Systemd Unit Summary

| Unit | Type | Trigger |
|---|---|---|
| llama-server.service | long-running | After network.target |
| qdrant.service | long-running | enabled at boot |
| raphael-rag.service | long-running | enabled at boot |
| jetson-clocks.service | oneshot | After multi-user.target |

All services are enabled and confirmed running with zero drift between defined intent and detected state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated into a single chip |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math/AI workloads |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform for GPU-accelerated computing |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for quantized LLMs |
| **UD-IQ4_XS** | Ultra-Dense 4-bit Extra-Small quantization — compresses model weights to ~4 bits per parameter |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents to an LLM at inference time |
| **nvpmodel** | NVIDIA power model CLI — selects predefined power/clock profiles on Jetson devices |
| **jetson_clocks** | NVIDIA utility that locks all CPU/GPU/encoder clocks to maximum frequency |
| **MAXN** | Maximum Performance mode (mode 0) — highest power draw, all cores at full speed |
| **nmcli** | Network Manager CLI — command-line tool for configuring network connections |
| **systemd** | Init system and service manager for Linux — handles boot, service lifecycle |
| **oneshot** | Systemd service type for tasks that run once and exit (not a daemon) |

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:17 PM EST.*
