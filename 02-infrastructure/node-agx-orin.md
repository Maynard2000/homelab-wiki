# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — **Qdrant** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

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

---

## Configuration & Components

### Services

Three systemd services are defined and enabled on `agx-orin`:

| Service | Port | Unit file | State |
|---|---|---|---|
| Qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port/unit TBD).

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split into two GGUF shards. The first shard (`00001-of-00002`) is the primary entry point. Key runtime parameters from the tuning playbook:

- **Context size:** 65,536 tokens
- **Bind address:** `0.0.0.0:8080` (all interfaces)
- **Binary path:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Service user:** `maynard`

### Power & Clock Configuration

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time service** (`jetson-clocks.service`) — a oneshot systemd unit that runs `/usr/bin/jetson_clocks` after `multi-user.target`, ensuring maximum performance from boot.
2. **Playbook enforcement** — the `tune-agx-architect.yml` playbook re-applies `nvpmodel -m 0` and `jetson_clocks` on each run.

### CUDA Environment

CUDA paths are configured via `/etc/profile.d/cuda.sh`, which exports:

- `PATH` — prepends `/usr/local/cuda/bin`
- `LD_LIBRARY_PATH` — prepends `/usr/local/cuda/lib64`

---

## Deployment & Wiring

### Network Configuration

The node uses **Wired connection 1** on interface `eno1` with DHCP (method4: auto). A Pi-hole DHCP reservation is expected for stable addressing. The baseline setup playbook (`setup-agx-orin.yml`) configures this via `nmcli` and reloads the connection if changes are detected.

### Ansible Playbooks

Two playbooks manage `agx-orin`:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline: sudo, network, apt, CUDA, power, Docker |
| `tune-agx-architect.yml` | Inference tuning: power lock, llama-server unit |

**`setup-agx-orin.yml`** performs:

- Passwordless sudo for user `maynard`
- Ethernet DHCP configuration on `eno1`
- APT cache update and safe upgrades
- Baseline package install: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- CUDA environment variable setup
- MAXN power mode and `jetson-clocks.service` creation
- Docker service enablement

**`tune-agx-architect.yml`** performs:

- Re-applies MAXN power mode and locked clocks
- Deploys the `llama-server.service` systemd unit configured for the Qwen4-35B Architect role with 65K context

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Drift & Reconciliation

The `profile_infra.yaml` snapshot (2026-12-03) shows `detected: unreachable` with `drift: present`. When the node comes back online, discovery should confirm all three services running and the Qwen4-35B model loaded on port 8080. The RAG knowledge hits from a prior discovery cycle confirm this expected state — all three services were previously detected as running with the correct model.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules (Advanced GPU eXperience) |
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **aarch64** | 64-bit ARM architecture, the instruction set used by the Jetson AGX Orin |
| **nvgpu** | NVIDIA GPU kernel driver module for Tegra-based SoCs |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an LLM prompt to ground responses in real data |
| **GGUF** | A binary file format for storing llama.cpp models, optimized for efficient inference |
| **UD-IQ4_XS** | A quantization scheme (4-bit importance-weighted) that compresses model weights while preserving accuracy |
| **Qdrant** | An open-source vector similarity search engine used as the RAG knowledge store |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **MAXN** | Maximum Performance power mode on Jetson devices (mode 0), unlocking all CPU/GPU cores at full clock |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to their maximum supported frequencies |
|

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:45 AM EST.*
