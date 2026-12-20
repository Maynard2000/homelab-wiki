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

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS** quantized to UD-IQ4_XS format, split across two GGUF shards:

- `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf`

Model path on disk: `/opt/models/UD-IQ4_XS/`. The server binds to `0.0.0.0:8080` with a **65,536-token context window** for deep multi-step reasoning.

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0) with locked clocks via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that locks clocks after `multi-user.target`.
2. **Ansible playbook** (`tune-agx-architect.yml`) — re-applies `nvpmodel -m 0` and `jetson_clocks` during tuning runs.

### CUDA Environment

CUDA paths are configured via `/etc/profile.d/cuda.sh`:

```
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | Inference tuning, llama-server unit deploy |

**`setup-agx-orin.yml`** performs:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via `nmcli` for Pi-hole DHCP reservation
- `apt` safe upgrades + baseline packages (curl, git, htop, tmux, cmake, build-essential, python3-venv)
- CUDA environment variables in `/etc/profile.d/cuda.sh`
- `nvpmodel -m 0` (MAXN power mode)
- `jetson-clocks.service` systemd unit for clock locking at boot
- Docker service started and enabled

**`tune-agx-architect.yml`** performs:

- Re-applies MAXN power mode and locked clocks
- Deploys the `llama-server.service` systemd unit configured for the Architect role (Qwen4-35B, 65536 context, bind `0.0.0.0:8080`)

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | `multi-user.target` |
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | *(system-managed)* |
| `raphael-rag.service` | long-running | *(system-managed)* |

### Network Ports

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant vector DB | HTTP/gRPC |
| 8002 | raphael-rag API | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Drift & Recovery

The node currently reports `drift: present` with `detected: unreachable`. When the node comes back online, discovery will re-populate detected roles and services. The defined intent (all three services enabled, tier-2 roles active) remains the authoritative target. If drift persists, verify SSH connectivity and that the node is powered on with network configured.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its Jetson embedded AI computing platforms |
| **SoC** | System on a Chip — all computing components integrated onto a single chip |
| **GGUF** | A file format for storing quantized language models used by llama.cpp |
| **UD-IQ4_XS** | A specific quantization scheme (Ultra-Dense 4-bit eXtra Small) reducing model size |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with external knowledge retrieval |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **MAXN** | Maximum Performance power mode on Jetson devices (highest clock speeds) |
| **nvpmodel** | NVIDIA power model CLI tool for setting Jetson power modes |
| **jetson_clocks** | NVIDIA CLI tool that locks CPU/GPU/EMC clocks to maximum frequency |
| **nmcli** | Network Manager command-line interface for configuring network connections |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks) |
| **drift** | Mismatch between defined intent and detected reality in IaC state tracking |
| **tier-2-deep-strategist** | Role designation for the node handling

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:35 PM EST.*
