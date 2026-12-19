# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — Qdrant vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

---

## Configuration & Components

### Services

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned (on-demand, port TBD) to support the vision-inference role.

### Loaded Model

The node serves **Qwen4-35B-A3B-UD-IQ4_XS** split across two GGUF shards (`00001-of-00002`). The model path is `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, served via llama.cpp's CUDA backend at 65,536-token context.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook locks the Jetson to maximum performance:

- **nvpmodel -m 0** — sets MAXN power mode (all CPU/GPU cores active)
- **jetson_clocks** — locks CPU, GPU, and memory clocks to their maximum frequencies

These are applied both at baseline setup (via a `jetson-clocks.service` oneshot unit) and re-applied during the architect tuning playbook.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

| Playbook | Role |
|---|---|
| `setup-agx-orin.yml` | Baseline OS, network, packages, CUDA |
| `tune-agx-architect.yml` | Power mode + llama-server unit |

#### Baseline Setup (`setup-agx-orin.yml`)

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Ethernet** — configures "Wired connection 1" on `eno1` via DHCP (for Pi-hole reservation)
3. **Packages** — installs curl, git, htop, tmux, cmake, build-essential, python3-venv
4. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH`
5. **Power mode** — sets `nvpmodel -m 0` (MAXN)
6. **jetson-clocks.service** — oneshot systemd unit locking clocks at boot
7. **Docker** — ensures Docker daemon is started and enabled

#### Architect Tuning (`tune-agx-architect.yml`)

1. Re-applies MAXN power mode and locked clocks
2. Deploys the `llama-server.service` systemd unit configured for the Architect role:
   - Binary: `/opt/llama.cpp/build/bin/llama-server`
   - Model: Qwen4-35B-A3B UD-IQ4_XS (shard 1 of 2)
   - Bind: `0.0.0.0:8080`
   - Context: 65,536 tokens
   - Service user: `maynard`

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (multi-user.target) |
| `llama-server.service` | long-running | Manual/enable |
| `qdrant.service` | long-running | Enabled at boot |
| `raphael-rag.service` | long-running | Enabled at boot |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-end Jetson embedded AI modules |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **GGUF** | A binary file format for storing quantized large language models, used by llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math workloads |
| **LD_LIBRARY_PATH** | Environment variable telling the Linux dynamic linker where to find shared libraries |
| **LLM** | Large Language Model — a neural network trained on text for generation and reasoning |
| **MAXN** | Maximum Power mode on Jetson devices — enables all CPU/GPU cores at full clock |
| **nGPU** | NVIDIA GPU — the integrated graphics/accelerator on Jetson SoCs |
| **nvpmodel** | NVIDIA's command-line tool for selecting power modes on Jetson hardware |
| **RAG** | Retrieval-Augmented Generation — a technique combining LLM output with retrieved knowledge from a vector store |
| **SoC** | System on a Chip — all core computing components integrated onto a single chip |
| **UD-IQ4_XS** | A quantization scheme (Unsloth Dynamic 4-bit Extra Small) reducing model size while preserving quality |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum for sustained performance |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **oneshot** | A systemd service type for tasks that run once and exit (e.g., boot-time configuration) |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:41 AM EST.*
