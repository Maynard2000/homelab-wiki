# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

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

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

Model path on disk: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

### Power & Clock Configuration

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`, ensuring clocks are pinned on every boot.
2. **Playbook enforcement** — the `tune-agx-architect.yml` playbook also runs `nvpmodel -m 0` and `jetson_clocks` before deploying the inference service, guaranteeing peak performance even after manual power-mode changes.

### CUDA Environment

CUDA paths are configured via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

### Network Configuration

Ethernet interface `eno1` is managed via NetworkManager under the connection name **"Wired connection 1"**, configured for DHCP (method4: auto). This allows Pi-hole to assign a consistent IP reservation.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for user `maynard` |
| Network | DHCP on `eno1` via nmcli |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` |
| Power | `nvpmodel -m 0` + `jetson-clocks.service` |
| Docker | Started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-...gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

This playbook locks power mode, then deploys the `llama-server.service` systemd unit configured for the Architect role with 65K context.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `jetson-clocks.service` | oneshot | Lock CPU/GPU clocks at boot |
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector database |
| `raphael-rag.service` | long-running | RAG retrieval API |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU driver interface on Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents to an LLM before it answers, improving accuracy |
| **LLM** | Large Language Model — AI model trained on massive text data to generate and reason about language |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform for GPU-accelerated computing |
| **DHCP** | Dynamic Host Configuration Protocol — network protocol that automatically assigns IP addresses |
| **nmcli** | NetworkManager Command Line Interface — tool for managing network connections on Linux |
| **systemd** | Init system and service manager for Linux — starts, stops, and monitors daemons |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time setup tasks) |
| **MAXN** | Maximum Performance power mode on Jetson — unlocks all CPU/GPU cores at highest clocks |
| **jetson_clocks** | NVIDIA utility that pins CPU, GPU, and memory clocks to maximum for consistent performance |
| **nvpmodel** | NVIDIA power-model command — selects predefined power/performance profiles on Jetson |
| **aarch64**

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:49 PM EST.*
