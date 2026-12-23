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

Three systemd services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | Role |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | LLM inference |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API |
| qdrant | 6333 | `qdrant.service` | Vector store |

The **llama-server** is the core inference workload. It serves the `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` model from `/opt/models/UD-IQ4_XS/`, bound to `0.0.0.0:8080` with a 65,536-token context window. The model is split across two GGUF shards to fit within available memory.

### Power & Clock Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at maximum frequency).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking during inference.

These are applied both at boot (via a dedicated `jetson-clocks.service` oneshot unit) and re-asserted whenever the tuning playbook runs.

### Baseline Setup

The `setup-agx-orin.yml` playbook handles initial provisioning:

- **Passwordless sudo** for the `maynard` user via `/etc/sudoers.d/maynard`.
- **Ethernet** configured on `eno1` with DHCP (connection name "Wired connection 1"), relying on Pi-hole DHCP reservation for a stable IP.
- **CUDA environment** exported via `/etc/profile.d/cuda.sh`, adding `/usr/local/cuda/bin` to `PATH` and `/usr/local/cuda/lib64` to `LD_LIBRARY_PATH`.
- **Build toolchain** installed: `cmake`, `build-essential`, `python3-venv`, plus CLI utilities (`curl`, `git`, `htop`, `tmux`).
- **[Docker](/glossary#docker)** enabled and started as a service.

---

## Deployment & Wiring

### systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector database |
| `raphael-rag.service` | long-running | RAG API backend |
| `jetson-clocks.service` | oneshot | Lock clocks at boot |

The `llama-server.service` unit is deployed by the `tune-agx-architect.yml` playbook. It runs as user `maynard`, executes `/opt/llama.cpp/build/bin/llama-server`, and starts after `network.target`. The unit description identifies it as the "AGX Orin Qwen4-35B Architect" role.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server | HTTP (OpenAI-compat) |
| 8002 | raphael-rag | HTTP (API) |
| 6333 | qdrant | HTTP (REST) |

All three services bind to `0.0.0.0`, making them reachable from other homelab nodes. The tier-1 node (`maynard-Z170N-Gaming-5`) also runs its own `llama-server` on port 8080, so clients must target the correct host when selecting a model tier.

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning |
| `tune-agx-architect.yml` | Power/clock tuning + llama-server deploy |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation). The tuning playbook sets `service_user: "maynard"` and `bind_host: "0.0.0.0"` as variables, making port and user changes straightforward.

### Drift Detection

`profile_infra.yaml` compares **defined** services (operator intent) against **detected** services (machine-observed reality). Currently all three services are detected running on their expected ports with the correct model loaded — drift is `none`. A future `vision-model` service is listed under `future` and excluded from drift calculations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — a complete computer (CPU, GPU, memory controller, I/O) on a single chip. The Jetson AGX Orin is one such SoC. |
| **GGUF** | A file format for storing quantized large language models, designed for use with llama.cpp. "Split across two shards" means the model is too large for one file and is divided into parts. |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit, Extra Small) that compresses model weights to ~4 bits each, reducing memory usage at a small quality cost. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response, improving factual accuracy. |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search — the backbone of the RAG pipeline. |
| **CUDA** | NVIDIA's parallel computing platform and API. It lets software harness the GPU for general-purpose computation, not just graphics. |
| **nvgpu** | The NVIDIA GPU kernel driver module on Linux, responsible for managing GPU hardware. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:34 PM EST.*
