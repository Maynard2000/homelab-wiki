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

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a two-part quantized GGUF model stored at `/opt/models/UD-IQ4_XS/`. The IQ4_XS quantization balances quality against the Jetson's memory constraints.

### Power & Clock Configuration

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum performance via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`.
2. **Playbook enforcement** — the `tune-agx-architect.yml` playbook re-applies `nvpmodel -m 0` and `jetson_clocks` whenever tuning runs.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA paths, power mode |
| `tune-agx-architect.yml` | LLM tuning, systemd unit deploy, clock locking |

#### `setup-agx-orin.yml` — Baseline Provisioning

This playbook performs initial node configuration:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** (`eno1`) configured via `nmcli` with DHCP (auto method) for Pi-hole DNS reservation
- **Package install**: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- **CUDA environment**: writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
- **Power mode**: sets `nvpmodel -m 0` (MAXN)
- **Clock lock service**: deploys and enables `jetson-clocks.service`
- **Docker**: ensures `docker` service is started and enabled

#### `tune-agx-architect.yml` — LLM Architect Tuning

This playbook configures `llama-server` for the Architect role:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

Key tasks:

1. Ensures MAXN power mode and locked clocks (`nvpmodel -m 0`, `jetson_clocks`)
2. Deploys the `llama-server.service` systemd unit to `/etc/systemd/system/llama-server.service` with description "llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

### Network

The node uses interface `eno1` with a DHCP-assigned address managed by the homelab's Pi-hole DNS. The connection name is `Wired connection 1`. SSH access is configured via the standard `ssh_port` from inventory.

### Drift & Recovery

Since `profile_infra.yaml` reports the node as **unreachable** with `drift: present`, the defined services (all three enabled) represent the desired state. When the node comes back online, discovery should confirm all three services running and the Qwen4-35B model loaded on port 8080. If drift persists, re-run `setup-agx-orin.yml` followed by `tune-agx-architect.yml` to reconcile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — an entire computer integrated into a single chip (CPU + GPU + memory controller + I/O) |
| **GPU** | Graphics Processing Unit — a processor optimized for parallel math, used here for AI inference acceleration |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before answering, improving factual accuracy |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp |
| **IQ4_XS** | A specific quantization scheme (4-bit, extra-small) that reduces model size at some quality cost |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU programming

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:10 AM EST.*
