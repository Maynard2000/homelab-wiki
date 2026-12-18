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

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` service runs the **Qwen4-35B-A3B** model in UD-IQ4_XS quantization. The model is split into two GGUF shards:

- `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf`

Model path on disk: `/opt/models/UD-IQ4_XS/`. Context window is set to **65,536 tokens** for deep multi-step reasoning. The server binds to `0.0.0.0:8080` for network-wide access.

### Power & Performance Tuning

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated `jetson-clocks.service` ensures clocks are re-applied on every boot.

---

## Deployment & Wiring

### Baseline Setup Playbook

The `setup-agx-orin.yml` Ansible playbook performs initial provisioning:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Network config** — Ethernet interface `eno1` set to DHCP ("Wired connection 1") for Pi-hole reservation
3. **Package install** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
4. **CUDA environment** — `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
5. **Power mode** — `nvpmodel -m 0` (MAXN)
6. **Clock locking** — `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`)
7. **Docker** — started and enabled

### Architect Tuning Playbook

The `tune-agx-architect.yml` playbook configures the inference role:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

This playbook also re-applies MAXN power mode and locked clocks, then deploys the `llama-server.service` systemd unit with description "llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)".

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant vector store | HTTP |
| 8002 | raphael-rag API | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit | Purpose |
|---|---|
| `qdrant.service` | Vector database |
| `raphael-rag.service` | RAG retrieval API |
| `llama-server.service` | CUDA inference server |
| `jetson-clocks.service` | Boot-time clock lock |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson modules (Advanced GPU eXperience) |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **GGUF** | A binary format for storing quantized large language models, used by llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math workloads |
| **LD_LIBRARY_PATH** | Environment variable telling the dynamic linker where to find shared libraries |
| **LLM** | Large Language Model — a neural network trained on text for generation and reasoning |
| **MAXN** | Maximum Power mode on Jetson devices — unlocks all CPU/GPU cores at full clock speed |
| **nGPU** | NVIDIA GPU — the integrated graphics/accelerator on Jetson SoCs |
| **nvpmodel** | NVIDIA command-line tool to set power/thermal profiles on Jetson hardware |
| **Pi-hole** | Network-level ad blocker that also serves as a DHCP server |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an LLM prompt to ground answers in real data |
| **SoC** | System on a Chip — all core computing components integrated onto a single circuit |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit Extra Small) that compresses model weights to reduce memory usage |
| **x86_64** | The 64-bit instruction set architecture used by Intel/AMD desktop CPUs |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:32 PM EST.*
