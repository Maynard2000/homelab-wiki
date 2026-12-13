# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG pipeline** (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

No drift exists between defined and detected state — the node matches its intended configuration exactly.

---

## Configuration & Components

### Services

Three services run persistently on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

A future **vision-model** service is planned (on-demand, port/unit TBD via inventory variables).

### Loaded Model

The `llama-server` instance is currently serving:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a quantized GGUF model split across two shards, running at **65 536 tokens** of context — the largest context window in the homelab.

### Network Configuration

The node is configured with a static IP via NetworkManager:

| Setting | Value |
|---|---|
| Static IP | `192.168.1.128/24` |
| Gateway | `192.168.1.1` |
| DNS | `192.168.1.2`, `1.1.1.1` |
| Interface | `eno1` (Wired connection 1) |

### Power & Performance Tuning

The node runs in **MAXN power mode** (mode 0) with locked clocks via `jetson_clocks`. A dedicated `jetson-clocks.service` ensures maximum performance is reapplied on every boot.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node configuration:

- Configures passwordless sudo for user `maynard`
- Sets static IPv4 via `nmcli` on `eno1`
- Updates apt cache and applies safe upgrades
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA PATH and `LD_LIBRARY_PATH` in `/etc/profile.d/cuda.sh`
- Sets Jetson power mode to MAXN (`nvpmodel -m 0`)
- Creates and enables `jetson-clocks.service` for boot-time clock locking
- Ensures Docker is started and enabled

**2. `tune-agx-architect.yml` — Architect Role Tuning**

This playbook configures `llama-server` for the deep-strategist role:

- Ensures MAXN power mode and locked clocks are active
- Deploys the `llama-server.service` systemd unit with:
  - Binary: `/opt/llama.cpp/build/bin/llama-server`
  - Model: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
  - Bind: `0.0.0.0:8080`
  - Context size: `65536`
  - Service user: `maynard`

### Systemd Units

| Unit | Purpose |
|---|---|
| `llama-server.service` | CUDA inference server (Architect role) |
| `qdrant.service` | Vector database for RAG |
| `raphael-rag.service` | RAG API layer |
| `jetson-clocks.service` | Boot-time clock lock (oneshot) |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server | HTTP (OpenAI-compat) |
| 8002 | raphael-rag | HTTP (API) |
| 6333 | qdrant | HTTP (vector store) |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single board. |
| **nvgpu** | NVIDIA GPU kernel driver for Tegra/Jetson platforms, enabling CUDA compute on ARM64. |
| **GGUF** | A binary model format used by llama.cpp for efficient local inference of quantized LLMs. |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit eXtra Small) that compresses model weights while preserving quality. |
| **MAXN** | Maximum Performance power mode on Jetson devices — unlocks all CPU/GPU cores at full clock. |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to their maximum frequency for sustained performance. |
| **nvpmodel** | NVIDIA command-line tool to switch between predefined power modes on Jetson hardware. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents from a vector store into an LLM's context to improve factual accuracy. |
| **Qdrant** | An open-source vector database optimized for similarity search, used here as the RAG knowledge store. |
| **nmcli** | Command-line interface for NetworkManager, used to configure network connections on Linux. |
| **systemd** | The init system and service manager on modern Linux; manages unit files for services, timers, and mounts. |
| **oneshot** | A systemd service type for tasks that run once and exit (as opposed to long-running daemons). |
| **tier-2-deep-strategist** | Homelab role designation for the node handling complex, multi-step reasoning tasks with large context windows. |
| **edge-ai-worker** | Homelab role designation indicating the node performs AI inference at the

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:47 PM EST.*
