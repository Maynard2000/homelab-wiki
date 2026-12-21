# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — **Qdrant** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

### Services

Three systemd services are defined and currently detected as running with zero drift:

| Service | Port | Unit File | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

A future **vision-model** service is planned (on-demand state) but not yet deployed.

### LLM Inference (llama-server)

The `llama-server` service runs the **Qwen4-35B-A3B** model quantized to **UD-IQ4_XS** format, split into two GGUF shards. The model file path is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

Key runtime parameters (from `tune-agx-architect.yml`):

| Parameter | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Bind host | `0.0.0.0` |
| Bind port | `8080` |
| Context size | `65536` tokens |
| Service user | `maynard` |

The systemd unit description reads: *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"*, confirming GPU-accelerated inference via CUDA on the Orin nvgpu.

### RAG Stack

- **Qdrant** (port `6333`) — vector similarity search engine for embedding storage and retrieval.
- **raphael-rag** (port `8002`) — the RAG API layer that queries Qdrant and feeds context to the LLM.

Together these form a self-contained retrieval-augmented generation pipeline on the same node, minimizing network hops between retrieval and inference.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node configuration:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Network**: Configures `Wired connection 1` on interface `eno1` with DHCP (method4: auto), intended for Pi-hole DHCP reservation
- **Packages**: Installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- **CUDA environment**: Sets `PATH` and `LD_LIBRARY_PATH` via `/etc/profile.d/cuda.sh`
- **Power mode**: Sets `nvpmodel -m 0` (MAXN — maximum performance)
- **Clock locking**: Creates `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) to run `/usr/bin/jetson_clocks` at boot
- **Docker**: Ensures Docker daemon is started and enabled

**2. `tune-agx-architect.yml` — Inference Tuning**

This playbook optimizes the node for its Architect role:

- **Power/clocks**: Runs `nvpmodel -m 0` and `jetson_clocks` (idempotent, `changed_when: false`)
- **Systemd unit**: Deploys the `llama-server.service` unit file to `/etc/systemd/system/` with the full inference configuration (model path, context size, bind address)

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP/gRPC |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

### Boot-Time Services

| Unit | Type | Purpose |
|---|---|---|
| `jetson-clocks.service` | oneshot | Lock CPU/GPU clocks to max |
| `llama-server.service` | long-running | LLM inference API |
| `qdrant.service` | long-running | Vector DB |
| `raphael-rag.service` | long-running | RAG API |
| `docker` | long-running | Container runtime |

### Drift Detection

The `profile_infra.yaml` discovery process compares **defined** (operator intent) against **detected** (machine reality). All three services match — no drift. The loaded model is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ARM64 / aarch64** | A 64-bit processor architecture used in mobile/embedded devices and servers; distinct from x86_64 (Intel/AMD desktop). |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **Docker** | A platform for running applications in isolated containers using OS-level virtualization. |
| **GGUF** | A binary file format for storing large language models, optimized for use with llama.cpp. |
| **GPU** | Graphics Processing Unit — a specialized electronic circuit designed for rapid mathematical calculation, used for AI inference. |
| **nvgpu** | NVIDIA's kernel-mode GPU driver interface, exposed on Jetson platforms. |
| **nvpmodel** | NVIDIA Jetson command-line tool to switch between predefined power/performance modes. |
| **jetson_clocks** | NVIDIA Jetson utility that locks CPU, GPU, and memory clocks at their maximum frequency for sustained peak performance. |
| **MAXN** |

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:05 AM EST.*
