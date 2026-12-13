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
| qdrant | 6333 | qdrant.service | running |
| raphael-rag | 8002 | raphael-rag.service | running |
| llama-server | 8080 | llama-server.service | running |

The **llama-server** instance is loaded with model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, served from `/opt/models/UD-IQ4_XS/`. It binds to `0.0.0.0:8080` with a context window of **65 536 tokens**, making it the homelab's primary deep-reasoning endpoint.

A future **vision-model** service is planned (state: on-demand) but not yet deployed.

### Power & Performance Tuning

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated systemd unit (`jetson-clocks.service`) ensures clocks are re-applied on every boot.

### Network Configuration

| Setting | Value |
|---|---|
| Static IP | 192.168.1.128/24 |
| Gateway | 192.168.1.1 |
| DNS | 192.168.1.2, 1.1.1.1 |
| Interface | eno1 ("Wired connection 1") |

Network is managed via NetworkManager (`nmcli`). The static IP is applied through the `setup-agx-orin.yml` baseline playbook.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks govern `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

Configures the node from scratch:

- Passwordless sudo for user `maynard`
- Static IPv4 via `nmcli` on interface `eno1`
- APT cache update + safe upgrades
- Baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- CUDA environment variables written to `/etc/profile.d/cuda.sh`
- MAXN power mode + `jetson_clocks` systemd unit
- Docker service enabled and started

**2. `tune-agx-architect.yml` — Architect Role Tuning**

Deploys the inference-specific configuration:

- Re-applies MAXN power mode and locked clocks
- Writes the `llama-server.service` systemd unit to `/etc/systemd/system/`
- Configures the service to run as user `maynard`
- Binary path: `/opt/llama.cpp/build/bin/llama-server`
- Model path: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- Binds `0.0.0.0:8080` with `--ctx-size 65536`

### Systemd Unit: llama-server.service

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target

[Service]
# Runs as maynard, executes llama-server with model + context flags
# RemainAfterExit ensures clean restart semantics

[Install]
WantedBy=multi-user.target
```

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (OpenAI-compat) |

### Drift Status

| State | Value |
|---|---|
| Defined | active |
| Detected | active |
| Drift | none |

The node is fully converged — no configuration drift detected.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance Jetson module targeting edge AI workloads with unified memory architecture |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU |
| **SoC** | System on a Chip — all major computing components integrated onto a single chip |
| **nvgpu** | NVIDIA GPU driver/kernel module for Jetson platforms |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an LLM's context to ground its answers |
| **Qdrant** | An open-source vector database used for storing and querying embeddings |
| **GGUF** | A binary model file format used by llama.cpp for efficient quantized model loading |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit eXtreme Small) that compresses model weights to reduce memory footprint |
| **MAXN** | Maximum Performance mode on Jetson devices — unlocks highest CPU/GPU clock speeds |
| **nvpmodel** | NVIDIA command-line tool to switch power modes on Jetson hardware |
| **jetson_clocks** | NVIDIA utility that locks all CPU/GPU/EMC clocks to their maximum frequency |
| **systemd** | The init system and service manager on Linux; manages unit files for daemons |
| **nmcli** | Command-line interface for NetworkManager; used to configure network connections |
| **Ansible** | An agentless automation

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:40 AM EST.*
