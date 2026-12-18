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

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter Mixture-of-Experts model quantized to UD-IQ4_XS format, split across two GGUF shards. The model path on disk is `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.

### Power & Clock Configuration

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated `jetson-clocks.service` ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Ethernet config | `eno1` via nmcli, DHCP reservation via Pi-hole |
| CUDA environment | `/etc/profile.d/cuda.sh` sets PATH & LD_LIBRARY_PATH |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock service | `jetson-clocks.service` (oneshot, multi-user.target) |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| Docker | Started and enabled |

**2. `tune-agx-architect.yml` — Inference Tuning**

| Task | Detail |
|---|---|
| Power/clocks | Re-applies `nvpmodel -m 0` + `jetson_clocks` |
| systemd unit | Deploys `llama-server.service` to `/etc/systemd/system/` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (inference) |

### Systemd Units

- **`jetson-clocks.service`** — oneshot, locks CPU/GPU clocks at boot, `RemainAfterExit=yes`, enabled via `multi-user.target`.
- **`llama-server.service`** — long-running, starts after `network.target`, runs the CUDA inference server with the Architect model.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents into an LLM prompt for grounded answers |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for quantized LLMs |
| **UD-IQ4_XS** | Ultra-Dense 4-bit quantization with extra-small block size — compresses model weights while preserving quality |
| **MoE** | Mixture of Experts — architecture where only a subset of parameters activates per token, enabling large total params with lower compute |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **LD_LIBRARY_PATH** | Environment variable telling the dynamic linker where to find shared libraries |
| **nmcli** | Network Manager command-line interface — manages network connections on Linux |
| **systemd** | Init system and service manager for Linux; manages unit files for services |
| **oneshot** | systemd service type for tasks that run once and exit (not a daemon) |
| **MAXN** | Maximum Performance power mode on Jetson — unlocks all CPU/GPU cores at highest clocks |
| **jetson_clocks** | NVIDIA utility that pins CPU, GPU, and memory clocks to their maximum frequencies |
| **nvpmodel** | NVIDIA power-model tool for selecting Jetson power/performance profiles |
| **Docker** | Container platform — packages apps with dependencies into isolated containers |
| **Drift** | Discrepancy between defined intent (desired state) and detected reality (actual state) |
| **Ansible** | Automation tool that executes YAML playbooks to configure remote hosts over SSH |
| **Qdrant** | Open-source vector database optimized for similarity search in RAG pipelines |
| **Context size** | Maximum number of tokens the model can consider in a single inference pass |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:16 PM EST.*
