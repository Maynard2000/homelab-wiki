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

### Inference Model

The `llama-server` service loads:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model quantized to IQ4_XS, served via llama.cpp with CUDA acceleration. The tune playbook configures it with:

- **Context size:** 65,536 tokens
- **Bind address:** `0.0.0.0:8080`
- **Binary path:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0) with locked clocks for maximum sustained throughput. Two mechanisms enforce this:

1. **`jetson-clocks.service`** — a oneshot systemd unit that runs `/usr/bin/jetson_clocks` at boot, locking CPU/GPU/EMC clocks to their maximum frequencies.
2. **`tune-agx-architect.yml` playbook** — re-applies `nvpmodel -m 0` and `jetson_clocks` whenever the Architect role is (re)configured.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | llama-server unit + model tuning |

**`setup-agx-orin.yml`** performs:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via NetworkManager for DHCP reservation (Pi-hole)
- APT cache refresh + safe upgrades
- Baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- CUDA environment variables written to `/etc/profile.d/cuda.sh`
- MAXN power mode + `jetson-clocks.service` creation
- Docker service enabled and started

**`tune-agx-architect.yml`** performs:

- Re-applies MAXN power mode and locked clocks
- Deploys the `llama-server.service` systemd unit with full CUDA inference configuration for the Qwen4-35B Architect role

### systemd Unit: llama-server

The deployed unit file (`/etc/systemd/system/llama-server.service`) is described as:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target
```

It binds to `0.0.0.0:8080` with a 65,536-token context window, running as user `maynard`.

### Network & Ports

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

The node connects via Ethernet on interface `eno1` using DHCP with a Pi-hole reservation for consistent addressing.

### Drift & Recovery

Since `profile_infra.yaml` reports the node as **unreachable**, any configuration changes must be validated once connectivity is restored. The defined state (three enabled services, MAXN clocks, Qwen4-35B model) is the target. Run both playbooks in sequence after reconnecting to ensure alignment.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC/module for edge AI and robotics workloads |
| **aarch64** | 64-bit ARM architecture; the instruction set used by Jetson AGX Orin |
| **SoC** | System on a Chip — all core computing components integrated onto a single chip |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — combining LLM inference with vector-store lookups for grounded answers |
| **Qdrant** | Open-source vector similarity search engine used as the RAG knowledge store |
| **GGUF** | File format for llama.cpp models; stores quantized weights and metadata |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) reducing model size at some quality cost |
| **llama.cpp** | Lightweight C++ inference framework for running GGUF models on CPU/GPU |
| **MAXN** | Maximum Performance mode on Jetson (`nvpmodel -m 0`); unlocks all CPU/GPU cores at full clock |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to maximum for sustained performance |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated computation |
| **systemd** | Init system and service manager on Linux; manages unit files for daemons |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks) |
| **Ansible** | Agentless automation tool using YAML playbooks to configure remote

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:43 PM EST.*
