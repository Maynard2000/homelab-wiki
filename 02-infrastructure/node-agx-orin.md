# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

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

Three systemd services are defined, enabled, and confirmed running on `agx-orin`:

| Service | Port | Unit File | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

The **llama-server** is the inference engine, currently loaded with `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. The **raphael-rag** API sits on port 8002 and provides the retrieval-augmented generation endpoint. **Qdrant** on port 6333 is the vector database backing the RAG pipeline.

### LLM Inference Configuration

The `tune-agx-architect.yml` Ansible playbook configures the llama-server for its Architect role with these key parameters:

| Parameter | Value |
|---|---|
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind address | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

The playbook also enforces **MAXN power mode** (`nvpmodel -m 0`) and locks CPU/GPU clocks via `jetson_clocks` to guarantee maximum throughput during inference.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- **Passwordless sudo** for the `maynard` user via `/etc/sudoers.d/maynard`
- **Ethernet** configured on `eno1` with DHCP (connection name: "Wired connection 1") for Pi-hole DNS reservation
- **CUDA environment** exported in `/etc/profile.d/cuda.sh` — sets `PATH` and `LD_LIBRARY_PATH` to `/usr/local/cuda`
- **Baseline packages**: curl, git, htop, tmux, cmake, build-essential, python3-venv
- **Docker** service started and enabled
- **jetson-clocks.service** — a [oneshot](/glossary#oneshot) [systemd](/glossary#systemd) unit that locks clocks at maximum performance on every boot

---

## Deployment & Wiring

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference API |
| 8002 | raphael-rag | RAG API endpoint |
| 6333 | qdrant | Vector DB |

### Systemd Units

| Unit | Type | Role |
|---|---|---|
| `llama-server.service` | long-running | CUDA inference server |
| `raphael-rag.service` | long-running | RAG API |
| `qdrant.service` | long-running | Vector store |
| `jetson-clocks.service` | oneshot | Boot-time clock lock |

All long-running services are set to `enabled` state, ensuring they start on boot. The `jetson-clocks.service` runs as a oneshot with `RemainAfterExit=yes` and is `WantedBy=multi-user.target`.

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, packages, CUDA, Docker) |
| `tune-agx-architect.yml` | LLM tuning (power mode, clocks, systemd unit) |

Both playbooks target `hosts: agx-orin` with `become: true` for root privileges. The tune playbook deploys the llama-server systemd unit directly via `ansible.builtin.copy` to `/etc/systemd/system/llama-server.service`.

### Drift Monitoring

The `profile_infra.yaml` file tracks three states per service: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work excluded from drift calculations). Currently all three services match between defined and detected states, yielding `drift: none`. A future `vision-model` service is declared but excluded from drift scoring until deployed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — specialized processor optimized for parallel math workloads like AI inference |
| **nvgpu** | NVIDIA GPU kernel driver — the Linux driver enabling CUDA compute on NVIDIA hardware |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and API for GPU-accelerated general-purpose computing |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized language models used by llama.cpp |
| **UD-IQ4_XS** | Ultra-Dense 4-bit quantization (extra-small) — a compression scheme that reduces model size by ~4× with minimal quality loss |
| **RAG** | Retrieval-Augmented Generation — technique where an LLM fetches relevant documents from a knowledge base before answering |
| **LLM** | Large Language Model — AI model trained on massive text corpora to generate and reason about language |
| **API** | Application Programming Interface — a network endpoint that programs can call to interact with a service |
| **systemd** | Linux init system and service manager — handles boot processes and keeps services running |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time setup tasks) |
| **Docker**

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:37 PM EST.*
