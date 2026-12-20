# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — **Qdrant** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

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

---

## Configuration & Components

### Services

Three systemd services are defined and enabled on `agx-orin`:

| Service | Port | Unit File | Purpose |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API backend |
| qdrant | 6333 | `qdrant.service` | Vector database |

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### Model Configuration

The `llama-server` runs the **Qwen4-35B-A3B** model with the following parameters (from `tune-agx-architect.yml`):

| Parameter | Value |
|---|---|
| Model file | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Model path | `/opt/models/UD-IQ4_XS/` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Context size | 65,536 tokens |
| Bind address | `0.0.0.0:8080` |
| Service user | `maynard` |

The model uses **UD-IQ4_XS** quantization split across two GGUF shards, enabling the 35B-parameter model to fit within the Jetson's unified memory.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at maximum frequency)
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, eliminating dynamic frequency scaling

These are applied both during tuning and at boot via a dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`, `WantedBy=multi-user.target`).

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Configuration**

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | `nmcli` configures `eno1` as "Wired connection 1" (DHCP) |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets `PATH` and `LD_LIBRARY_PATH` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Boot clocks | `jetson-clocks.service` locks clocks at boot |
| Docker | Ensures `docker` service is started and enabled |

**2. `tune-agx-architect.yml` — Architect Role Tuning**

| Task | Detail |
|---|---|
| Power lock | `nvpmodel -m 0` + `jetson_clocks` (idempotent) |
| systemd unit | Deploys `llama-server.service` to `/etc/systemd/system/` |
| Unit description | "llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)" |
| Dependencies | `After=network.target` |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP (vector DB API) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Drift & Reconciliation

The `profile_infra.yaml` snapshot (2026-12-03) shows `detected: unreachable` with `drift: present`. The RAG knowledge hits confirm all three services were previously observed running with the correct model loaded (`Qwen4-35B-A3B-UD-IQ4_XS-00001-of-0000`). Once the node comes back online, discovery should reconcile detected state to match defined intent. The `registered: false` flag indicates the node is not yet formally enrolled in the inventory's active registry.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant documents before generating a response, grounding outputs in real data. |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp to store quantized model weights. |
| **UD-IQ4_XS** | A specific quantization scheme (Ultra-Dense 4-bit Extra-Small) that compresses model weights to ~4 bits per parameter, drastically reducing memory usage. |
| **NVGPU** | NVIDIA GPU — the generic kernel driver interface for NVIDIA graphics hardware on Linux. |
| **MAXN** | Maximum Power Now — the Jetson power mode (mode 0) that activates all CPU/GPU cores at full clock speed. |
| **`nvpmodel`** | NVIDIA's command-line tool for switching between predefined power modes on Jetson devices. |
| **`jetson_clocks`** | NVIDIA utility that locks all hardware clocks (CPU, GPU, memory) to their maximum frequency for deterministic performance. |
| **systemd** | The init system and service manager on modern Linux; manages startup, dependencies, and restart policies for daemons. |
| **oneshot** | A systemd service type for tasks that run once and exit (as opposed to long-running daemons).

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:47 AM EST.*
