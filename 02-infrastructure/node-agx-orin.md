# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves the homelab as the **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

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

Three systemd-managed services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

The loaded model on port 8080 is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, a 35B-parameter Mixture-of-Experts model quantized to UD-IQ4_XS and split across two GGUF shards.

### Inference Tuning

The `tune-agx-architect.yml` Ansible playbook configures the llama-server for its Architect role:

- **Power mode:** `nvpmodel -m 0` (MAXN — maximum performance)
- **Clock locking:** `jetson_clocks` pins CPU/GPU clocks to their maximum frequency
- **Service user:** `maynard`
- **Binary path:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080` (all interfaces)
- **Context size:** 65,536 tokens

### Baseline Setup

The `setup-agx-orin.yml` playbook handles initial provisioning:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via NetworkManager for DHCP reservation
- CUDA environment variables set in `/etc/profile.d/cuda.sh` (`PATH` and `LD_LIBRARY_PATH`)
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- `jetson-clocks.service` created as a oneshot systemd unit to lock clocks on every boot
- [Docker](/glossary#docker) service enabled and started

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector store) | HTTP |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `llama-server.service` | long-running | CUDA inference server |
| `raphael-rag.service` | long-running | RAG knowledge API |
| `qdrant.service` | long-running | Vector database |
| `jetson-clocks.service` | oneshot | Lock clocks at boot |

### Ansible Playbooks

| Playbook | Role |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning & hardening |
| `tune-agx-architect.yml` | Inference tuning & model config |

### Future Services

A **vision-model** service is planned (state: `on-demand`) to leverage the Jetson's camera interfaces for vision inference workloads.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single chip |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for quantized LLMs |
| **UD-IQ4_XS** | Ultra-Dense 4-bit Importance Quantization (extra-small) — a quantization scheme that compresses model weights to ~4 bits while preserving quality |
| **MoE** | Mixture of Experts — architecture where only a subset of parameters activate per token, enabling large models with lower compute cost |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents from a vector store into an LLM's context to improve accuracy |
| **Qdrant** | Open-source vector database used for storing and searching document embeddings |
| **Context size** | Maximum number of tokens (words/fragments) the model can consider at once; 65,536 allows very long documents |
| **MAXN** | Maximum Performance power mode on Jetson — unlocks all CPU cores and GPU clocks |
| **nvpmodel** | NVIDIA power model CLI tool for setting Jetson power modes |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/EMC clocks to maximum frequency for consistent performance |
| **systemd** | Init system and service manager for Linux — manages startup, dependencies, and restarts |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks) |
| **Docker** | Container platform for packaging and running applications in isolated environments |
| **aarch64** | 64-bit ARM architecture — the instruction set used by the Jetson AGX Orin |
| **Ansible** | Automation tool that configures servers via YAML playbooks over SSH |
| **NetworkManager** | Linux daemon for controlling network connections (nmcli is its CLI) |
| **Drift** | Mismatch between defined intent and detected reality — `drift: none` means everything matches |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:43 PM EST.*
