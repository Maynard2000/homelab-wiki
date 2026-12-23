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
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

The loaded model on port 8080 is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, confirming the two-shard quantized model is active.

### Power & Clock Configuration

The node runs at **MAXN power mode** (mode 0) with locked clocks via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`, ensuring maximum CPU/GPU clocks are locked on every boot.
2. **Playbook enforcement** — the `tune-agx-architect.yml` playbook also applies `nvpmodel -m 0` and `jetson_clocks` before deploying the inference service, guaranteeing peak performance even after manual power-mode changes.

### CUDA Environment

CUDA paths are configured globally via `/etc/profile.d/cuda.sh`:

```
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

This ensures all users and services can locate CUDA binaries and shared libraries without per-service environment hacks.

### Network Baseline

The Ethernet interface (`eno1`) is configured via NetworkManager (`nmcli`) as **"Wired connection 1"** with DHCP (`method4: auto`). The playbook notes this is set up for a **Pi-hole DHCP reservation**, meaning the node gets a stable IP address assigned by the network's Pi-hole DHCP server rather than a static config on the node itself.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**`setup-agx-orin.yml`** — Baseline provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up Ethernet via `nmcli` for DHCP reservation
- Runs `apt update` + safe upgrades
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment in `/etc/profile.d/`
- Sets MAXN power mode and creates `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** — Inference tuning:

- Re-applies MAXN power mode and locked clocks
- Deploys the `llama-server.service` systemd unit configured for the Architect role
- Binds to `0.0.0.0:8080` with 65,536-token context
- Uses model path `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- Runs as user `maynard`

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference (Qwen4-35B) |
| 8002 | raphael-rag | RAG API endpoint |
| 6333 | qdrant | Vector database |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `raphael-rag.service` | long-running | enabled |
| `qdrant.service` | long-running | enabled |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

### Drift Detection

The `profile_infra.yaml` inventory snapshot (dated 2026-12-03) confirms zero drift: all three defined services are detected as running on their expected ports, and the loaded model matches the expected GGUF shard. The node status is `active` across defined, detected, and future states.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all computing components (CPU, GPU, memory controller) integrated onto a single chip |
| **nvgpu** | NVIDIA GPU kernel driver; the Linux driver exposing NVIDIA GPU hardware to userspace |
| **GGUF** | A binary file format for storing quantized large language models, used by llama.cpp |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit, Extra Small) that compresses model weights to reduce memory usage while preserving quality |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform for GPU-accelerated general-purpose computing |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector store before generating a response |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings |
| **systemd** | The init system and service manager on most modern Linux distributions; manages startup, dependencies, and restarts |
| **oneshot** | A systemd service type that runs a single command and exits (as opposed to a long-running daemon) |
| **MAXN** | Maximum Performance power mode on Jetson devices — unlocks all CPU cores and GPU clocks at their highest frequencies |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to maximum for consistent peak

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:58 PM EST.*
