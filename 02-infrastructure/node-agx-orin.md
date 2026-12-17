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

This is a multi-part GGUF model quantized to IQ4_XS precision, served via llama.cpp with CUDA acceleration. The tune playbook configures it with:

- **Context size:** 65,536 tokens
- **Bind address:** `0.0.0.0:8080`
- **Binary path:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Service user:** `maynard`

### Power & Performance Tuning

The node is locked to maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum performance)
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies

These are applied both at baseline setup and reinforced in the tune playbook.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS configuration |
| `tune-agx-architect.yml` | Inference tuning & systemd unit |

### Baseline Setup (`setup-agx-orin.yml`)

The setup playbook performs these tasks in order:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Network configuration** — sets `Wired connection 1` (interface `eno1`) to DHCP via `nmcli`, intended for Pi-hole DHCP reservation
3. **System updates** — apt cache refresh + safe upgrades
4. **Package installs** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
5. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
6. **Power mode** — runs `nvpmodel -m 0` (MAXN)
7. **Clock locking** — creates `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) to run `jetson_clocks` at boot
8. **Docker** — ensures Docker daemon is started and enabled

### Architect Tuning (`tune-agx-architect.yml`)

This playbook re-deploys the `llama-server.service` systemd unit with the full Architect configuration:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target
```

It also re-applies `nvpmodel -m 0` and `jetson_clocks` to guarantee maximum clocks before inference begins.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Drift & Registration

The node is currently **not registered** (`registered: false`) in the IaC inventory and reports **unreachable** at discovery time. All defined services and roles represent the operator's authoritative intent. When the node comes back online, discovery should confirm the three services and two roles, clearing drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an LLM prompt to ground responses in factual data |
| **GGUF** | A binary model file format used by llama.cpp for efficient local inference |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that reduces model size at the cost of minor precision loss |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface on Jetson platforms |
| **MAXN** | The maximum-performance power mode on Jetson devices (mode 0 in `nvpmodel`) |
| **jetson_clocks** | A Jetson utility that locks CPU/GPU/memory clocks to maximum frequency for consistent peak performance |
| **nvpmodel** | NVIDIA's power-model management tool on Jetson; selects predefined power/performance profiles |
| **nmcli** | Command-line interface for NetworkManager; used to configure network connections |
| **systemd** | The init system and service manager on Linux; manages unit files for services |
| **oneshot** | A systemd service type for tasks that run once and exit (as opposed to long-running daemons) |
| **Drift** | A mismatch between defined intent (what the operator wants) and detected state (what's actually running) |
| **Tier-1 / Tier-2** | Homelab inference hierarchy — tier-1 is fast/low-latency (small model), tier-2 is deep/reasoning-heavy (large model) |
| **Qdrant

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:53 AM EST.*
