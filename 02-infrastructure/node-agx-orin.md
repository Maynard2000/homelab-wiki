# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/glossary#qdrant)** vector store plus the raphael-rag [API](/glossary#api) — serving as both an inference engine and a knowledge-retrieval backend. [Future](/glossary#future) planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

Three systemd services run on `agx-orin`, all defined as `enabled` and confirmed `running` by discovery:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | llama-server.service | running |
| raphael-rag | 8002 | raphael-rag.service | running |
| qdrant | 6333 | qdrant.service | running |

The **llama-server** is the inference engine. It loads the model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (a two-shard GGUF file) and binds to `0.0.0.0:8080` with a context window of **65,536 tokens**. The binary lives at `/opt/llama.cpp/build/bin/llama-server` and the model path is `/opt/models/UD-IQ4_XS/`.

**Qdrant** provides vector storage on port 6333 for the RAG pipeline. **raphael-rag** is the API layer on port 8002 that orchestrates retrieval-augmented generation queries against Qdrant.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **nvpmodel -m 0** — sets the Jetson to MAXN power mode (all CPU cores and [GPU](/glossary#gpu) clocks at maximum).
- **jetson_clocks** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking during inference.

These are applied both at runtime (via the tune playbook) and at boot (via a dedicated `jetson-clocks.service` oneshot unit created by `setup-agx-orin.yml`).

### Baseline Setup

The `setup-agx-orin.yml` playbook handles initial provisioning:

- Passwordless sudo for user `maynard`
- Ethernet interface `eno1` configured via NetworkManager (`Wired connection 1`) with DHCP for Pi-hole reservation
- Safe apt upgrades and baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- CUDA environment variables exported via `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH and `/usr/local/cuda/lib64` to LD_LIBRARY_PATH)
- Docker service enabled and started

---

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (inference API) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector store) | HTTP/gRPC |

### Systemd Units

| Unit file | Purpose |
|---|---|
| llama-server.service | CUDA inference server for Qwen4-35B |
| qdrant.service | Vector database |
| raphael-rag.service | RAG orchestration API |
| jetson-clocks.service | Oneshot: lock clocks at boot |

The `llama-server.service` unit is deployed by `tune-agx-architect.yml` and described as "llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)". It starts after `network.target`.

### Playbooks

| Playbook | Role |
|---|---|
| setup-agx-orin.yml | Baseline provisioning (network, packages, CUDA, power) |
| tune-agx-architect.yml | Inference tuning (MAXN mode, llama-server unit) |

Both playbooks target `hosts: agx-orin` with `become: true` (root privileges). The tune playbook runs as user `maynard` for the service context.

### Drift Monitoring

`profile_infra.yaml` tracks defined vs. detected state. All three services are defined as `enabled` and detected as `running` with matching ports. The loaded model is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080. Drift is `none`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **GGUF** | A file format for storing quantized large language models, designed for use with llama.cpp. Models can be split into multiple shards (e.g., `-00001-of-00002`). |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Deep 4-bit eXtra-Small) that compresses model weights to ~4 bits per parameter, reducing memory usage while preserving quality. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is enriched by fetching relevant documents from a vector store before generating output. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings used in RAG pipelines. |
| **CUDA** | NVIDIA's parallel computing platform and API model that allows GPU-accelerated computation, essential for fast LLM inference on NVIDIA hardware. |
| **nvpmodel** | NVIDIA's power management tool for Jetson devices. Mode 0 (MAXN) unlocks maximum CPU/GPU performance. |
| **jetson_clocks** | A Jetson utility that locks CPU, GPU, and EMC (memory controller) clocks to their maximum supported frequencies for consistent peak performance. |
| **MAXN** | The highest power mode on Jetson AGX Orin, enabling all CPU cores and GPU at full clock speeds. |
| **systemd** | The init system and service manager on Linux. Services are defined as `.service` unit files and managed via `systemctl`. |
| **oneshot**

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:14 AM EST.*
