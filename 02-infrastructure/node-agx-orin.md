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

### Services

Three systemd-managed services run on `agx-orin`, all defined as `enabled` and confirmed `running`:

| Service | Port | Unit File | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

A future **vision-model** service is planned (on-demand state) but not yet deployed.

### Loaded Model

The [llama-server](/glossary#llama-server) instance is serving:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35B-parameter Mixture-of-Experts model with 3B active parameters, quantized to UD-IQ4_XS format and split across two GGUF shards. The model file resides at `/opt/models/UD-IQ4_XS/` and is served with a **65,536-token context window** — far larger than the tier-1 node's setup — enabling deep multi-step reasoning.

### Power & Clock Configuration

The node runs at maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking during inference.

These are applied both at baseline setup (via `setup-agx-architect.yml`) and re-applied in the tuning playbook (`tune-agx-architect.yml`) to ensure consistency.

### Baseline Setup

The `setup-agx-orin.yml` playbook configures the node from scratch:

- **Passwordless sudo** for the `maynard` user via `/etc/sudoers.d/maynard`
- **Ethernet** configured on `eno1` with DHCP (connection name: "Wired connection 1") for Pi-hole DNS reservation
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH and lib64 to LD_LIBRARY_PATH)
- **Baseline packages**: curl, git, htop, tmux, cmake, build-essential, python3-venv
- **[Docker](/glossary#docker)** started and enabled
- **`jetson-clocks.service`** created as a oneshot systemd unit to lock clocks on every boot

---

## Deployment & Wiring

### Ports

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference API (OpenAI-compatible) |
| 8002 | raphael-rag | RAG retrieval API |
| 6333 | qdrant | Vector database API |

The llama-server binds to `0.0.0.0:8080`, making it accessible across the network.

### Systemd Units

| Unit | Type | Role |
|---|---|---|
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector store |
| `raphael-rag.service` | long-running | RAG API layer |
| `jetson-clocks.service` | oneshot | Clock lock at boot |

The `llama-server.service` unit is deployed by `tune-agx-architect.yml` with the description "llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)" and ordered `After=network.target`.

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, Docker |
| `tune-agx-architect.yml` | Power mode, clocks, llama-server unit |

The tuning playbook runs as user `maynard`, deploys the systemd unit to `/etc/systemd/system/llama-server.service`, and ensures MAXN power mode with locked clocks before starting inference.

### Drift Detection

`profile_infra.yaml` compares **defined** (operator intent) against **detected** (machine-observed) state. All three services match — no drift. The `future` entries (vision-model) are excluded from drift calculations per the schema's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated into a single chip |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads |
| **nvgpu** | NVIDIA GPU kernel driver module on Jetson platforms |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for quantized LLMs |
| **UD-IQ4_XS** | Ultra-Dense 4-bit quantization with extra-small block size — a compression scheme reducing model size while preserving quality |
| **MoE** | Mixture of Experts — architecture where only a subset of parameters activate per token (here: 3B active of 35B total) |
| **RAG** | Retrieval-Augmented Generation — technique that fetches relevant documents from a vector store to ground LLM responses |
| **Qdrant** | Open-source vector database optimized for similarity search |
| **systemd** | Init system and service manager for Linux — handles boot, service lifecycle, and dependencies |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks like clock locking) |
| **nvpmodel** | NVIDIA power model tool — selects predefined power/clock profiles on Jetson devices |

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:56 AM EST.*
