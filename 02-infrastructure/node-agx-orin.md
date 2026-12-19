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
| llama-server | 8080 | llama-server.service | enabled |
| raphael-rag | 8002 | raphael-rag.service | enabled |
| qdrant | 6333 | qdrant.service | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split across two GGUF shards. The primary shard path is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binds to `0.0.0.0:8080` with a **65,536-token context window**, making it suitable for deep multi-step reasoning and long-document analysis.

### Power & Performance Tuning

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated systemd unit (`jetson-clocks.service`) re-applies clock locks on every boot to ensure consistent inference throughput.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for `maynard` user |
| Network | Ethernet (`eno1`) via NM, DHCP reservation |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot, boot-time) |
| Docker | Started and enabled |

**2. `tune-agx-architect.yml` — Inference Tuning**

| Task | Detail |
|---|---|
| Power | Re-asserts MAXN + jetson_clocks |
| Systemd unit | Deploys `llama-server.service` to `/etc/systemd/system/` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model | Qwen4-35B-A3B UD-IQ4_XS shard 1 |
| Bind | `0.0.0.0:8080`, ctx-size 65536 |
| Service user | `maynard` |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector DB) | HTTP/gRPC |

### Systemd Units

- **`llama-server.service`** — CUDA inference server for the Architect role. Starts after `network.target`.
- **`jetson-clocks.service`** — Oneshot unit that locks CPU/GPU clocks at boot. `RemainAfterExit=yes`, `WantedBy=multi-user.target`.
- **`qdrant.service`** — Vector database daemon.
- **`raphael-rag.service`** — RAG API server.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line designation for high-performance Jetson modules (Advanced GPU eXperience) |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **GGUF** | A binary file format for storing model weights used by llama.cpp; supports quantized models |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math workloads |
| **LD_LIBRARY_PATH** | Environment variable telling the Linux dynamic linker where to find shared libraries |
| **LLM** | Large Language Model — a neural network trained on text for generation and reasoning tasks |
| **MAXN** | Maximum Performance power mode on Jetson devices (mode 0), unlocking all CPU/GPU cores at full clock |
| **NMCLI** | Network Manager Command Line Interface — tool for configuring network connections on Linux |
| **nvgpu** | NVIDIA GPU kernel driver module for Tegra/SoC platforms |
| **RAG** | Retrieval-Augmented Generation — a technique combining a vector database with an LLM to ground responses in external knowledge |
| **SoC** | System on Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single die |
| **UD-IQ4_XS** | A quantization scheme (Unsloth Dynamic 4-bit Extra Small) that compresses model weights to ~4 bits per parameter for reduced memory usage |
| **nvpmodel** | NVIDIA command-line tool for switching power modes on Jetson devices |
| **jetson_clocks** | NVIDIA utility that pins CPU, GPU, and EMC clocks to their maximum frequencies for sustained performance |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:48 AM EST.*
