# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time, so detected roles and services are empty. The defined intent remains authoritative.

---

## Configuration & Components

### Services

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` runs **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** from `/opt/models/UD-IQ4_XS/`. Key tuning parameters from the `tune-agx-architect.yml` playbook:

| Parameter | Value |
|---|---|
| Context size | 65 536 tokens |
| Bind address | `0.0.0.0:8080` |
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Service user | `maynard` |

### Power & Performance

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and `jetson_clocks` to pin CPU/GPU clocks at maximum. A dedicated `jetson-clocks.service` ensures clocks are re-applied on every boot.

---

## Deployment & Wiring

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The Ansible playbook performs initial provisioning:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Network** — configures "Wired connection 1" on `eno1` with DHCP (auto), relying on Pi-hole DHCP reservation for a stable IP
3. **System packages** — installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
4. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
5. **Power mode** — sets `nvpmodel -m 0` (MAXN) and creates `jetson-clocks.service`
6. **Docker** — ensures Docker daemon is started and enabled

### Architect Tuning Playbook (`tune-agx-architect.yml`)

This playbook reconfigures `llama-server` for the Architect role:

- Applies MAXN power mode and locked clocks
- Deploys a systemd unit (`llama-server.service`) with the Qwen4-35B model, 65k context, bound to `0.0.0.0:8080`

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP/gRPC |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (`multi-user.target`) |
| `llama-server.service` | long-running | Boot (`network.target`) |
| `qdrant.service` | long-running | Boot |
| `raphael-rag.service` | long-running | Boot |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant context before generating a response, improving factual accuracy. |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single board. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **nvgpu** | NVIDIA GPU kernel driver module; the accelerator type identifier for Jetson devices. |
| **MAXN** | Maximum Performance power mode on Jetson devices — unlocks all CPU cores and GPU clocks for peak throughput. |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking. |
| **nvpmodel** | NVIDIA power-model management tool on Jetson; mode 0 = MAXN (all cores active). |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp for storing quantized model weights. |
| **IQ4_XS** | A quantization scheme (importance-matrix 4-bit extra-small) that compresses model weights to ~4 bits per parameter, reducing memory usage at minimal quality loss. |
| **Qdrant** | An open-source vector similarity search engine used as the RAG knowledge store. |
| **Drift** | In IaC (Infrastructure as Code), the difference between *defined* intent and *detected* reality. "Drift: present" means the node's live state doesn't match the declared configuration. |
| **IaC** | Infrastructure as Code — managing server configuration through declarative, version-controlled files rather than manual setup. |
| **Tier-1 / Tier-2** | The homelab's inference hierarchy: tier-1 (`maynard`) handles fast, small-model tasks; tier-2 (`agx-orin`) handles deep, large-model reasoning. |
| **aarch64** | The 64-bit ARM architecture, used by the Jetson AGX Orin's CPU. |
| **oneshot** | A systemd service type for tasks that run once and exit (e.g., applying

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:02 PM EST.*
