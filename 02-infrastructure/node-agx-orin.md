# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves the homelab as the **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag [API](/06-learning/how-rag-works) — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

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

The **llama-server** is the primary inference endpoint. It serves the model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` from `/opt/models/UD-IQ4_XS/`, bound to `0.0.0.0:8080` with a context window of **65,536 tokens**. The binary lives at `/opt/llama.cpp/build/bin/llama-server` and runs under the `maynard` service user.

**Qdrant** provides the vector database on port 6333, and **raphael-rag** exposes the retrieval-augmented generation API on port 8002, querying Qdrant for relevant context before passing augmented prompts to the [LLM](/06-learning/how-rag-works).

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU cores and GPU at full clock).
- **`jetson_clocks`** — locks CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking during inference.

These commands run both at provisioning time and on every boot via a dedicated `jetson-clocks.service` unit.

### Baseline Setup

The `setup-agx-orin.yml` playbook handles initial provisioning:

- Passwordless sudo for the `maynard` user
- Ethernet (`eno1`) configured via NetworkManager for DHCP reservation through Pi-hole
- CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) set in `/etc/profile.d/cuda.sh`
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- [Docker](/glossary#docker) service enabled and started
- Safe apt upgrades applied

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector store) | HTTP/gRPC |

### Systemd Units

| Unit | Purpose |
|---|---|
| `llama-server.service` | CUDA inference server for Qwen4-35B |
| `raphael-rag.service` | RAG API backend |
| `qdrant.service` | Vector database |
| `jetson-clocks.service` | Boot-time clock lock (oneshot) |

The `llama-server.service` unit is deployed by the `tune-agx-architect.yml` playbook via `ansible.builtin.copy` to `/etc/systemd/system/llama-server.service`. It declares `After=network.target` and runs the llama.cpp binary with the Architect model path, bind address, port, and context size as parameters.

### Ansible Playbooks

| Playbook | Repo | Purpose |
|---|---|---|
| `setup-agx-orin.yml` | lab-runner | Baseline provisioning |
| `tune-agx-architect.yml` | lab-runner | Power tuning + llama-server deploy |

### Drift Detection

The `profile_infra.yaml` file defines expected services and compares them against machine-observed state. All three services (llama-server, raphael-rag, qdrant) are defined as `enabled` and detected as `running`, with the correct model loaded on port 8080. Drift is reported as **none**.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ARM64 / aarch64** | A processor architecture using 64-bit RISC instructions, common in embedded and mobile devices — unlike the x86_64 used in most desktops. |
| **SoC** | System on a Chip — all core components (CPU, GPU, memory controller) integrated onto a single chip. |
| **CUDA** | NVIDIA's parallel computing platform and API, allowing general-purpose processing on NVIDIA GPUs. |
| **GGUF** | A file format for storing large language models optimized for use with llama.cpp. |
| **UD-IQ4_XS** | A quantization scheme that compresses model weights to ~4-bit precision, reducing memory usage at a small quality trade-off. |
| **Context window** | The maximum number of tokens (word fragments) a model can consider at once — here 65,536 tokens. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the LLM prompt for better accuracy. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **nvpmodel** | NVIDIA's power-mode management tool for Jetson devices; mode 0 = MAXN (maximum performance). |
| **jetson_clocks** | A Jetson utility that locks CPU/GPU/memory clocks to maximum frequency for consistent performance. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages how services start, stop, and restart. |
| **Drift** | The difference between declared intent (what should be running) and observed reality (what is actually running). |
| **oneshot** | A systemd service type for tasks that run once and exit (e.g

---
*Curated by Raphael from Git + RAG on 2026-12-23 04:10 PM EST.*
