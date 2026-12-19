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
| qdrant | 6333 | qdrant.service | enabled |
| raphael-rag | 8002 | raphael-rag.service | enabled |
| llama-server | 8080 | llama-server.service | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a two-shard GGUF model at UD-IQ4_XS quantization, configured for 65,536-token context.

### Power & Clock Configuration

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum performance via `jetson_clocks`. A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | llama-server systemd unit + model tuning |

### Baseline Setup (`setup-agx-orin.yml`)

The baseline playbook performs:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Ethernet configuration** — `Wired connection 1` on interface `eno1` set to DHCP (auto) for Pi-hole reservation
3. **Package installation** — curl, git, htop, tmux, cmake, build-essential, python3-venv
4. **CUDA environment** — `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
5. **Power mode** — `nvpmodel -m 0` (MAXN)
6. **Clock locking** — `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`)
7. **Docker** — started and enabled

### Architect Tuning (`tune-agx-architect.yml`)

This playbook deploys the production `llama-server` systemd unit:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080`
- **Context size:** 65,536 tokens
- **Service user:** `maynard`
- **Power:** Re-applies `nvpmodel -m 0` and `jetson_clocks` before service start

The systemd unit description reads: *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"* with `After=network.target`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Connectivity Notes

- SSH access via standard port (defined in inventory)
- All services bind `0.0.0.0` for LAN-wide access
- Node is **not registered** in discovery (`registered: false`) — it must be manually addressed or re-registered

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; lower power than x86 but increasingly competitive for inference |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **Docker** | Container runtime that packages applications with dependencies into portable images |
| **GGUF** | File format for llama.cpp models; stores quantized weights and metadata in a single file |
| **GPU** | Graphics Processing Unit — massively parallel processor ideal for neural network math |
| **IaC** | Infrastructure as Code — managing servers through declarative config files and automation |
| **LLM** | Large Language Model — neural network trained on text, capable of generation and reasoning |
| **nGPU** | NVIDIA GPU driver subsystem on Jetson (Tegra) platforms |
| **nvpmodel** | NVIDIA command-line tool to set power/clock profiles on Jetson devices |
| **Pi-hole** | Network-level ad blocker that also acts as DHCP server (used for IP reservations) |
| **Qdrant** | Open-source vector similarity search engine used for RAG retrieval |
| **RAG** | Retrieval-Augmented Generation — pattern where an LLM queries a vector DB for context before answering |
| **SoC** | System on a Chip — all computing components integrated onto a single circuit |
| **systemd** | Init system and service manager on Linux; manages startup, dependencies, and restarts |
| **UD-IQ4_XS** | Quantization scheme — 4-bit importance-weighted quantization with extra-small group size; reduces model size ~4× with minimal quality loss |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/EMC clocks to maximum frequency for sustained performance |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:48 PM EST.*
