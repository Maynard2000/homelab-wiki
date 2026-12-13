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
| qdrant | 6333 | `qdrant.service` | enabled / running |
| raphael-rag | 8002 | `raphael-rag.service` | enabled / running |
| llama-server | 8080 | `llama-server.service` | enabled / running |

A future **vision-model** service is planned (on-demand, port TBD) to support the vision-inference role.

### Loaded Model

The `llama-server` instance serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model quantised to IQ4_XS precision, split across two shards. The model path on disk is `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. Context window is set to **65 536 tokens**, and the server binds to `0.0.0.0:8080` for network-wide access.

### Network Configuration

The node uses a static IPv4 address configured via NetworkManager:

| Setting | Value |
|---|---|
| Static IP | `192.168.1.128/24` |
| Gateway | `192.168.1.1` |
| DNS servers | `192.168.1.2`, `1.1.1.1` |
| Interface | `eno1` (Wired connection 1) |

### Power & Performance Tuning

The Jetson runs in **MAXN power mode** (mode 0) with clocks locked to maximum via `jetson_clocks`. A dedicated systemd oneshot unit (`jetson-clocks.service`) applies the clock lock at every boot, ensuring consistent GPU/CPU performance for inference workloads.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node setup:

- Configures passwordless sudo for the `maynard` user
- Sets static IP via `nmcli` on `eno1`
- Updates apt cache and applies safe upgrades
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) in `/etc/profile.d/cuda.sh`
- Sets Jetson power mode to MAXN (`nvpmodel -m 0`)
- Creates and enables `jetson-clocks.service` for boot-time clock locking
- Ensures Docker is started and enabled

**2. `tune-agx-architect.yml` — Architect Role Tuning**

This playbook configures the node specifically for its tier-2 deep strategist role:

- Ensures MAXN power mode and locked clocks (idempotent re-application)
- Deploys the `llama-server.service` systemd unit with Architect-specific parameters:
  - Binary: `/opt/llama.cpp/build/bin/llama-server`
  - Model: `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
  - Bind: `0.0.0.0:8080`
  - Context size: `65536`
  - Service user: `maynard`

### systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `jetson-clocks.service` | oneshot | Lock clocks at boot |
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector database |
| `raphael-rag.service` | long-running | RAG API server |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector store API) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (OpenAI-compat LLM API) |

### Drift Status

The node reports **zero drift** — defined roles, detected roles, and running services all match. The IaC profile (`profile_infra.yaml`) confirms `status.drift: none`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — a complete computer (CPU, GPU, memory controller, I/O) on a single chip. |
| **GGUF** | A file format for storing large language models optimised for CPU/GPU inference with llama.cpp. |
| **IQ4_XS** | A quantisation scheme that compresses model weights to ~4-bit integers with extra-small block sizes, reducing memory usage at minimal quality loss. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before answering, improving factual accuracy. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **nvgpu** | NVIDIA's kernel-level GPU driver module for Jetson/embedded devices. |
| **MAXN** | Maximum Performance power mode on Jetson devices — unlocks all CPU/GPU cores at full clock speed. |
| **jetson_clocks** | A Jetson utility that locks CPU, GPU, and memory clocks to their maximum frequencies for consistent performance. |
| **nvpmodel** | NVIDIA's

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:43 AM EST.*
