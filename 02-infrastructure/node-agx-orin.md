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
| llama-server | 8080 | `llama-server.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| qdrant | 6333 | `qdrant.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter Mixture-of-Experts model with 3B active parameters, quantized to UD-IQ4_XS format and split across two GGUF shards. The server binds to `0.0.0.0:8080` with a **65,536-token context window**, optimized for deep multi-step reasoning rather than fast code completion.

### Power & Performance Tuning

The node runs at maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum performance, all CPU/GPU cores active).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` systemd unit and re-applied by the `tune-agx-architect.yml` playbook.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | Inference tuning, llama-server unit deploy |

**`setup-agx-orin.yml`** performs initial provisioning:

- Configures passwordless sudo for the `maynard` user.
- Sets up `Wired connection 1` (interface `eno1`) via DHCP for Pi-hole reservation.
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
- Configures CUDA environment (`/etc/profile.d/cuda.sh`) with `PATH` and `LD_LIBRARY_PATH`.
- Sets power mode to MAXN and creates `jetson-clocks.service` for boot-time clock locking.
- Ensures Docker is started and enabled.

**`tune-agx-architect.yml`** deploys the inference stack:

- Re-applies `nvpmodel -m 0` and `jetson_clocks`.
- Writes the `llama-server.service` systemd unit targeting the Qwen4-35B model at `/opt/models/UD-IQ4_XS/`.
- Binary path: `/opt/llama.cpp/build/bin/llama-server`.
- Binds to `0.0.0.0:8080` with `--ctx-size 65536`.

### Key Paths

| Item | Path |
|---|---|
| llama-server binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model file | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| CUDA profile | `/etc/profile.d/cuda.sh` |
| systemd unit | `/etc/systemd/system/llama-server.service` |

### Network Exposure

The node exposes three ports on the local network:

| Port | Service | Access |
|---|---|---|
| 8080 | llama-server (LLM inference) | LAN-wide (`0.0.0.0`) |
| 8002 | raphael-rag (RAG API) | LAN |
| 6333 | qdrant (vector DB) | LAN |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents to an LLM before generation |
| **GGUF** | GPT-Generated Unified Format — file format for llama.cpp models, supports quantization metadata |
| **UD-IQ4_XS** | Ultra-Dense 4-bit quantization with extra-small group size — compresses model weights while preserving quality |
| **MoE** | Mixture of Experts — architecture where only a subset of parameters activate per token (35B total, 3B active) |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API |
| **MAXN** | Maximum Performance power mode on Jetson — enables all CPU/GPU cores at full clock |
| **nvpmodel** | NVIDIA power model CLI tool for setting Jetson power modes |
| **jetson_clocks** | NVIDIA utility that locks hardware clocks to maximum frequency |
| **systemd** | Init system and service manager for Linux — manages unit files for services |
| **Docker** | Container runtime — packages applications with dependencies into portable containers |
| **aarch64** | 64-bit ARM architecture — the instruction set used by the Jetson's CPU |
| **Qdrant** | Open-source vector similarity search engine used for RAG embeddings storage |
| **Drift** | Discre

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:03 AM EST.*
