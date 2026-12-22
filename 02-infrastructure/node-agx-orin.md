# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/glossary#qdrant)** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

### Running Services

Three systemd services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | LLM inference (Qwen4-35B) |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API backend |
| qdrant | 6333 | `qdrant.service` | Vector database |

The loaded model on port 8080 is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, a two-shard quantized model stored at `/opt/models/UD-IQ4_XS/`.

### Power & Clock Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** sets the power mode to **MAXN** (mode 0), unlocking all CPU and GPU cores at full clock.
- **`jetson_clocks`** locks CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking during inference.

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clock locking persists across reboots, triggered after `multi-user.target`.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- **Passwordless sudo** for the `maynard` user via `/etc/sudoers.d/maynard`.
- **Ethernet** configured on interface `eno1` with DHCP (connection name "Wired connection 1"), intended for Pi-hole DHCP reservation.
- **CUDA environment** exported via `/etc/profile.d/cuda.sh`, adding `/usr/local/cuda/bin` to `PATH` and `/usr/local/cuda/lib64` to `LD_LIBRARY_PATH`.
- **Baseline packages** installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
- **[Docker](/glossary#docker)** started and enabled.
- **Safe apt upgrades** applied with a 1-hour cache validity window.

---

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Protocol | Access |
|---|---|---|---|
| llama-server | 8080 | HTTP | `0.0.0.0` (all interfaces) |
| raphael-rag | 8002 | HTTP | Internal API |
| qdrant | 6333 | HTTP/gRPC | Internal vector store |

The llama-server binds to `0.0.0.0:8080`, making it reachable from other homelab nodes for inference requests.

### Systemd Unit: llama-server

The `tune-agx-architect.yml` playbook deploys the systemd unit to `/etc/systemd/system/llama-server.service` with these key parameters:

| Parameter | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |
| Dependency | `After=network.target` |

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, packages, CUDA, power) |
| `tune-agx-architect.yml` | Deploy tuned llama-server unit for Architect role |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation). The tune playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying the updated service unit, ensuring clocks are locked even if the node was rebooted without the oneshot service.

### Drift Monitoring

`profile_infra.yaml` tracks defined vs. detected state for all services. Currently `drift: none` — every defined service (qdrant, raphael-rag, llama-server) is detected as running on its expected port with the expected model loaded. Future services (vision-model) are excluded from drift calculations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before answering, grounding responses in real data. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for RAG pipelines. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and API for general-purpose GPU computing. |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized LLM weights, used by llama.cpp. |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit eXtreme Small) that compresses model weights to ~4 bits per parameter, reducing memory usage. |
| **nvpmodel** | NVIDIA's power-model CLI tool for Jetson devices; mode 0 = MAXN (maximum performance). |
| **jetson_clocks** | A Jetson utility that locks CPU, GPU, and memory clocks to maximum frequency for consistent performance. |
| **systemd** | The init system and service manager on Linux; manages startup, dependencies, and restarts of daemons. |
| **oneshot** | A systemd service type for tasks that run once and exit (e.g.,

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:58 AM EST.*
