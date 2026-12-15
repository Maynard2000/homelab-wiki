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
| raphael-rag | 8002 | `raphael-rag.service` | RAG API server |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned in on-demand mode (port and unit TBD).

### Loaded Model

The `llama-server` instance runs:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter Mixture-of-Experts model (3B active parameters) quantised to IQ4_XS format, split across two GGUF shards. It is served at **65 536 tokens** of context — the full context window needed for deep multi-step reasoning tasks.

### Baseline Setup (`setup-agx-orin.yml`)

The Ansible playbook `setup-agx-orin.yml` performs initial provisioning:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** configured on `eno1` with DHCP (connection name: "Wired connection 1") for Pi-hole DNS reservation
- **Package installs:** curl, git, htop, tmux, cmake, build-essential, python3-venv
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH and lib64 to LD_LIBRARY_PATH)
- **Power mode** set to MAXN (`nvpmodel -m 0`)
- **Clock locking** via a dedicated `jetson-clocks.service` oneshot unit that runs `jetson_clocks` at boot
- **Docker** started and enabled

### Architect Tuning (`tune-agx-architect.yml`)

The playbook `tune-agx-architect.yml` reconfigures `llama-server` specifically for the Architect role:

- Re-applies MAXN power mode and `jetson_clocks`
- Deploys a systemd unit at `/etc/systemd/system/llama-server.service`
- Binds to `0.0.0.0:8080`
- Sets context size to **65536**
- Model path: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- Binary path: `/opt/llama.cpp/build/bin/llama-server`
- Service user: `maynard`

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector ops) |
| 8002 | raphael-rag | HTTP (API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (multi-user.target) |
| `llama-server.service` | long-running | Boot (after network) |
| `qdrant.service` | long-running | Boot |
| `raphael-rag.service` | long-running | Boot |

### Ansible Playbooks

| Playbook | Repo | Purpose |
|---|---|---|
| `setup-agx-orin.yml` | lab-runner | Baseline provisioning |
| `tune-agx-architect.yml` | lab-runner | LLM role tuning |

### Connectivity Notes

- SSH access uses the inventory-defined `ssh_port` and IP address
- The node is **not registered** (`registered: false`) in the current IaC snapshot, meaning it may be offline or recently decommissioned from active discovery
- Ethernet interface `eno1` is the primary network path, relying on DHCP for addressing

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant context before generating a response |
| **MoE** | Mixture of Experts — a model architecture where only a subset of parameters ("experts") are active per token, reducing compute while maintaining capacity |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp for storing quantised model weights |
| **IQ4_XS** | A quantisation scheme (4-bit, extra-small) that compresses model weights to reduce memory usage |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single board |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **MAXN** | Maximum Performance power mode on Jetson devices (`nvpmodel -m 0`), unlocking all CPU/GPU cores at full clock |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to their maximum frequencies for consistent performance |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart |
| **oneshot** | A systemd service type for tasks that run once and exit (e.g., applying clock settings at boot) |
| **Docker** | A container platform that packages applications into portable, isolated containers |
| **IaC** | Infrastructure as Code

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:13 AM EST.*
