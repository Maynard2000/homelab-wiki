# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65,536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time, so detected roles and services are empty. The defined intent remains authoritative.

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

The `llama-server` runs **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter Mixture-of-Experts model quantized to IQ4_XS format. Key inference parameters from the tuning playbook:

| Parameter | Value |
|---|---|
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Context size | 65,536 tokens |
| Bind | `0.0.0.0:8080` |
| Service user | `maynard` |

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook locks the Jetson to maximum performance:

- **`nvpmodel -m 0`** — sets MAXN power mode (all CPU/GPU cores active at max frequency)
- **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum supported frequencies, eliminating dynamic scaling latency

These are applied both at runtime (via the tuning playbook) and at boot (via a dedicated `jetson-clocks.service` oneshot unit).

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for user `maynard` via `/etc/sudoers.d/maynard` |
| Network | Static DHCP reservation via `nmcli` on `eno1` ("Wired connection 1") |
| Packages | `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv` |
| CUDA env | `/etc/profile.d/cuda.sh` sets `PATH` and `LD_LIBRARY_PATH` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Boot clocks | `jetson-clocks.service` (oneshot, `WantedBy=multi-user.target`) |
| Docker | Started and enabled |

**2. `tune-agx-architect.yml` — Inference Tuning**

Deploys the `llama-server.service` systemd unit with the Architect role configuration (Qwen4-35B model, 65K context, CUDA inference). Also re-applies MAXN power mode and locked clocks before deploying the unit.

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `jetson-clocks.service` | oneshot | Lock clocks at boot |
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector database |
| `raphael-rag.service` | long-running | RAG API layer |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector store API) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (OpenAI-compat inference) |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single chip |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module on Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique where an LLM queries a vector database for relevant context before answering |
| **MoE** | Mixture of Experts — model architecture that activates only a subset of parameters per token, reducing compute cost |
| **IQ4_XS** | A quantization format (4-bit, extra-small) that compresses model weights to save memory with minimal quality loss |
| **GGUF** | File format used by llama.cpp to store quantized model weights |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **MAXN** | Maximum Performance power mode on Jetson — all cores run at highest clock speed |
| **nvpmodel** | NVIDIA command-line tool to switch Jetson power modes |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum frequency |
| **systemd** | Init system and service manager on Linux — handles boot, service lifecycle, and dependencies |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time setup tasks) |
| **Docker** | Container platform that packages applications with their dependencies into portable images |
| **nmcli** | Command-line tool for controlling NetworkManager (network connections on Linux) |
| **aarch64** | 64-bit ARM architecture — the instruction set used by the Jetson AGX Orin |
| **Drift** | Mismatch between defined intent (what should be running) and

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:25 AM EST.*
