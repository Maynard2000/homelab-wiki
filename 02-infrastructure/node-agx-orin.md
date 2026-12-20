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

| Service | Port | Unit File | State |
|---|---|---|---|
| Qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port/unit TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter Mixture-of-Experts model quantized to 4-bit with Unsloth Dynamic quantization. The model is split across two GGUF shards and served with a **65,536-token context window**, enabling deep multi-step reasoning that the tier-1 node's 7B coder model cannot match.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at maximum frequency).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, eliminating dynamic frequency scaling.

These are applied both at boot (via a dedicated `jetson-clocks.service` oneshot unit) and re-asserted during the tuning playbook run.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via NetworkManager for DHCP reservation through Pi-hole
- CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) set in `/etc/profile.d/cuda.sh`
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Docker service started and enabled
- Safe apt upgrades applied

---

## Deployment & Wiring

### Network Endpoints

| Service | Port | Protocol |
|---|---|---|
| SSH | 22 (default) | TCP |
| llama-server | 8080 | HTTP |
| raphael-rag | 8002 | HTTP |
| Qdrant | 6333 | HTTP/gRPC |

The `llama-server` binds to `0.0.0.0:8080`, making it reachable from other homelab nodes. The tier-1 node (`maynard-Z170N-Gaming-5`) also serves on port 8080 with its own model — routing logic upstream distinguishes them by host.

### Systemd Unit: llama-server

The `tune-agx-architect.yml` playbook deploys the systemd unit directly:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080`
- **Context size:** 65,536 tokens
- **Service user:** `maynard`
- **Ordering:** `After=network.target`

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, packages, CUDA, Docker) |
| `tune-agx-architect.yml` | Power tuning + llama-server unit deployment |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation).

### Drift & Reconciliation

The `profile_infra.yaml` snapshot (2026-12-03) shows `drift: present` because discovery found the node unreachable — no live services were detected. The **defined** state (all three services enabled, model loaded) remains the authoritative intent. Once the node comes back online, a discovery refresh should clear the drift flag.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules |
| **ARM64 / aarch64** | A 64-bit processor architecture used in mobile/embedded devices; contrasted with x86_64 (desktop/server) |
| **SoC** | System on a Chip — all computing components (CPU, GPU, memory controller) integrated into one package |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface for Jetson devices |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant context before answering |
| **GGUF** | A file format for storing quantized LLM weights, designed for use with llama.cpp |
| **UD-IQ4_XS** | Unsloth Dynamic 4-bit Extra-Small quantization — compresses model weights to ~4 bits each for memory efficiency |
| **MoE** | Mixture of Experts — an architecture where only a subset of model parameters activate per token, giving large capacity with lower compute cost |
| **Context window** | The maximum number of tokens (words/fragments) the model can "see" at once; 65,536 tokens ≈ ~50,000 words |
| **nvpmodel** | NVIDIA command-line tool to set power modes on Jetson devices (mode 0 = MAXN = maximum performance) |
| **jetson_clocks** | NVIDIA utility that locks all hardware clocks to maximum frequency,

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:02 PM EST.*
