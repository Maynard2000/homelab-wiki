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

A future on-demand service is planned:

| Service | Port | Unit | State |
|---|---|---|---|
| vision-model | *(TBD)* | *(TBD)* | on-demand |

### Loaded Model

The `llama-server` instance is configured to serve:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a quantized GGUF model split across two shards, stored at `/opt/models/UD-IQ4_XS/`.

### Power & Clock Configuration

The node runs in **MAXN power mode** (mode 0) with clocks locked to maximum performance via `jetson_clocks`. A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures clocks are re-locked on every boot after `multi-user.target`.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | llama-server systemd unit + model tuning |

#### `setup-agx-orin.yml` — Baseline Configuration

This playbook performs initial provisioning:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** configured on interface `eno1` (connection name: "Wired connection 1") with DHCP, reserved via Pi-hole
- **Package install**: curl, git, htop, tmux, cmake, build-essential, python3-venv
- **CUDA environment**: `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
- **Power mode**: `nvpmodel -m 0` (MAXN)
- **Clock lock service**: `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`)
- **Docker**: started and enabled

#### `tune-agx-architect.yml` — Architect Role Tuning

This playbook deploys the inference server tuned for the tier-2 deep strategist role:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

Tasks:
1. Ensure MAXN power mode and locked clocks (`nvpmodel -m 0`, `jetson_clocks`)
2. Deploy updated `llama-server.service` systemd unit to `/etc/systemd/system/`

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (inference) |

### Network & Registration

The node is **not registered** in the inventory (`registered: false`). Its endpoint details (IP, SSH port, FQDN) are sourced from `INVENTORY.agx-orin.*` variables. The Ethernet connection uses DHCP with a Pi-hole reservation for stable addressing.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules |
| **SoC** | System on a Chip — all computing components integrated onto a single circuit |
| **aarch64** | 64-bit ARM architecture, the instruction set used by the Jetson's CPU |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — combining LLM inference with a vector-search knowledge base |
| **GGUF** | File format for llama.cpp models; supports quantization and memory-mapped loading |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) reducing model size at some quality cost |
| **ctx_size** | Context window size — maximum tokens the model can consider in one inference pass |
| **MAXN** | Maximum Performance mode on Jetson (`nvpmodel -m 0`), enabling all CPU/GPU cores at full clock |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to their maximum frequencies |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **systemd** | The init system and service manager on Linux; manages unit files for daemons |
| **oneshot** | A systemd service type that runs once and exits (used here for boot-time clock locking) |
| **DHCP** | Dynamic Host Configuration Protocol — automatic IP assignment; paired with Pi-hole reservation for stability |
| **Pi-hole** | Network-level ad blocker that also acts as a DHCP server, enabling static reservations |
| **Drift** | Discrepancy between defined intent (what should be running) and detected state (what is actually running) |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:38 AM EST.*
