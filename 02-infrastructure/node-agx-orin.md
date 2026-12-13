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

The **llama-server** instance is loaded with the model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, served from `/opt/models/UD-IQ4_XS/`. It binds to `0.0.0.0:8080` with a context size of **65 536 tokens**, making it accessible to other homelab nodes on the LAN.

A future **vision-model** service is planned (on-demand state) to leverage the Jetson's camera and CUDA capabilities, though its port and unit are not yet finalized.

### Power & Performance Tuning

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures clocks are re-applied on every boot after `multi-user.target`.

### Network Configuration

Static IPv4 is configured on interface `eno1` via NetworkManager (`nmcli`):

| Setting | Value |
|---|---|
| IP address | 192.168.1.128/24 |
| Gateway | 192.168.1.1 |
| DNS servers | 192.168.1.2, 1.1.1.1 |
| Connection name | Wired connection 1 |

### CUDA Environment

CUDA paths are exported system-wide via `/etc/profile.d/cuda.sh`, adding `/usr/local/cuda/bin` to `PATH` and `/usr/local/cuda/lib64` to `LD_LIBRARY_PATH`.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node setup:

- Configures passwordless sudo for user `maynard`
- Sets static IP via `nmcli` on `eno1`
- Runs `apt update` and safe upgrades
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Deploys CUDA environment profile script
- Sets MAXN power mode and creates `jetson-clocks.service`
- Ensures Docker is started and enabled

**2. `tune-agx-architect.yml` — Role-Specific Tuning**

This playbook configures the node for its Architect role:

- Re-applies MAXN power mode and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit targeting the Qwen4-35B model
- Sets service user to `maynard`
- Binary path: `/opt/llama.cpp/build/bin/llama-server`
- Model path: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- Binds to `0.0.0.0:8080` with 65 536-token context

### Key Ports

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector DB API |
| 8002 | raphael-rag | RAG retrieval API |
| 8080 | llama-server | LLM inference API |

### systemd Units

| Unit | Type | Purpose |
|---|---|---|
| jetson-clocks.service | oneshot | Lock clocks at boot |
| qdrant.service | long-running | Vector store |
| raphael-rag.service | long-running | RAG pipeline |
| llama-server.service | long-running | LLM inference |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — a complete computer integrated into a single chip |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads |
| **nvgpu** | NVIDIA GPU driver/kernel module for Jetson platforms |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents into an LLM prompt for grounded answers |
| **LLM** | Large Language Model — a neural network trained on text to generate and reason about language |
| **GGUF** | GPT-Generated Unified Format — file format for quantized llama.cpp models |
| **UD-IQ4_XS** | Ultra-Dense 4-bit quantization, extra-small variant — a compression scheme reducing model size with minimal quality loss |
| **Qwen4-35B-A3B** | A 35-billion-parameter Qwen4 model with 3B active parameters (Mixture-of-Experts architecture) |
| **Context size** | Maximum number of tokens the model can consider in a single prompt window |
| **MAXN** | Maximum Performance power mode on Jetson — unlocks all CPU/GPU cores at full clock |
| **jetson_clocks** | NVIDIA utility that pins CPU, GPU, and memory clocks to their maximum frequencies |
| **nvpmodel** | NVIDIA power-model command to select Jetson power profiles |
| **systemd** | Init system and service manager for Linux; manages unit files for startup/shutdown |
| **oneshot** | A systemd service type that runs

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:26 PM EST.*
