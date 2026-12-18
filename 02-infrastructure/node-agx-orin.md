# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

Three services are defined and enabled on the node:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### Loaded Model

The `llama-server` instance on port **8080** serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model file (split across two shards) quantized at IQ4_XS precision, running through the llama.cpp CUDA backend.

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

This playbook performs initial node configuration:

| Task | Detail |
|---|---|
| Passwordless sudo | Grants `maynard` NOPASSWD sudo via `/etc/sudoers.d/maynard` |
| Network | Configures `eno1` (Wired connection 1) for DHCP with Pi-hole DNS reservation |
| Packages | Installs curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA paths | Sets `PATH` and `LD_LIBRARY_PATH` via `/etc/profile.d/cuda.sh` |
| Power mode | Runs `nvpmodel -m 0` (MAXN) |
| Clock lock | Creates and enables `jetson-clocks.service` |
| Docker | Ensures Docker daemon is started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook configures the llama-server for the Architect (tier-2) role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind address | `0.0.0.0:8080` |
| Context size | 65,536 tokens |

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` to guarantee maximum performance before inference begins, then deploys the systemd unit file to `/etc/systemd/system/llama-server.service`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit | Purpose |
|---|---|
| `qdrant.service` | Vector database for RAG retrieval |
| `raphael-rag.service` | RAG API layer (retrieval + augmentation) |
| `llama-server.service` | CUDA-accelerated LLM inference server |
| `jetson-clocks.service` | Oneshot — locks clocks at boot |

### Drift & Remediation

The node currently reports **unreachable** at discovery time. When connectivity is restored, re-run both playbooks to reconcile defined intent with live state:

```bash
ansible-playbook setup-agx-orin.yml
ansible-playbook tune-agx-architect.yml
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line designation for high-performance embedded Jetson modules |
| **SoC** | System on a Chip — all computing components integrated onto a single chip |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads |
| **nvgpu** | NVIDIA GPU kernel driver for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents to an LLM before generation |
| **GGUF** | File format for llama.cpp models; stores weights + metadata in a single file |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) reducing model size with minimal quality loss |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose computing |
| **LLM** | Large Language Model — AI model trained on text to generate and reason about language |
| **Context size** | Maximum number of tokens (word-pieces) the model can consider at once |
| **MAXN** | Maximum Power Mode on Jetson — unlocks all performance headroom |
| **`nvpmodel`** | NVIDIA CLI tool to set power/thermal profiles on Jetson devices |
| **`jetson_clocks`** | NVIDIA CLI tool that pins CPU/GPU/memory clocks to maximum frequency |
| **systemd** | Init system and service manager for Linux; manages unit files for daemons |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks) |

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:55 PM EST.*
