# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves the homelab as the **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/glossary#qdrant)** vector store plus the raphael-rag [API](/glossary#api) — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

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

The **llama-server** instance is loaded with `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, bound to `0.0.0.0:8080` with a context window of **65,536 tokens**. The model binary lives at `/opt/llama.cpp/build/bin/llama-server` and the model file at `/opt/models/UD-IQ4_XS/`.

**Qdrant** provides the vector database on port 6333, and **raphael-rag** exposes the retrieval-augmented generation API on port 8002. Together they form the knowledge-retrieval backend that feeds context into inference requests.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at maximum frequency).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking during inference.

These commands run both at boot (via a dedicated `jetson-clocks.service` oneshot unit) and are re-applied whenever the tuning playbook executes.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- **Passwordless sudo** for the `maynard` user via `/etc/sudoers.d/maynard`.
- **Ethernet** configured on interface `eno1` with DHCP (connection name "Wired connection 1"), intended for a Pi-hole DHCP reservation.
- **CUDA environment** exported via `/etc/profile.d/cuda.sh`, adding `/usr/local/cuda/bin` to `PATH` and `/usr/local/cuda/lib64` to `LD_LIBRARY_PATH`.
- **Baseline packages** installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
- **[Docker](/glossary#docker)** service started and enabled.

---

## Deployment & Wiring

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference API (OpenAI-compatible) |
| 8002 | raphael-rag | RAG retrieval API |
| 6333 | qdrant | Vector database |

All services bind to `0.0.0.0`, making them reachable across the network. SSH access uses the standard port defined in the inventory.

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | system boot |
| `raphael-rag.service` | long-running | system boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

The `llama-server.service` unit is deployed by the `tune-agx-architect.yml` playbook, which copies the unit file to `/etc/systemd/system/llama-server.service` with mode `0644`. The `jetson-clocks.service` is a oneshot unit with `RemainAfterExit=yes`, ensuring clocks are locked immediately after boot and stay locked.

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (sudo, network, CUDA, packages) |
| `tune-agx-architect.yml` | Power mode, clock locking, llama-server unit deploy |

Both playbooks target `hosts: agx-orin` with `become: true` (root privileges). The tuning playbook runs as the `maynard` service user and deploys the full systemd unit definition inline.

### Drift Monitoring

The `profile_infra.yaml` file tracks three states per service: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work excluded from drift calculations). Currently all three services match between defined and detected states, yielding `drift: none`. A future `vision-model` service is listed under the future state with `on-demand` activation, excluded from drift scoring.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single board. |
| **GGUF** | A file format for storing quantized large language models, designed for efficient loading in llama.cpp. |
| **UD-IQ4_XS** | A quantization scheme (Unsloth Dynamic 4-bit, Extra Small) that compresses model weights to ~4 bits per parameter, reducing memory usage at minimal quality loss. |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents from a knowledge base and injects them into the LLM prompt for better accuracy. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings used in RAG pipelines. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **nvgpu** | The NVIDIA GPU kernel driver module on Linux, required for CUDA workloads on Jetson platforms. |
| **nvp

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:52 PM EST.*
