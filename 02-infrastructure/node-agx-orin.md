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

The `llama-server` service runs:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter Mixture-of-Experts model quantised to IQ4_XS format, split across two GGUF shards. It is served via llama.cpp compiled with CUDA support for the Orin GPU.

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins all clock domains (CPU, GPU, memory) to their maximum frequencies, preventing dynamic downclocking.

A dedicated `jetson-clocks.service` systemd unit ensures clock locking survives reboots (oneshot, `RemainAfterExit=yes`, `WantedBy=multi-user.target`).

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | `nmcli` configures `eno1` as "Wired connection 1" (DHCP) |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` oneshot unit |
| Docker | Ensures `docker` service is started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

This playbook re-deploys the `llama-server.service` systemd unit with the Architect role configuration and re-applies MAXN power mode + locked clocks before starting inference.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (inference) | HTTP |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `qdrant.service` | standard | Vector database |
| `raphael-rag.service` | standard | RAG retrieval API |
| `llama-server.service` | standard | CUDA inference server |
| `jetson-clocks.service` | oneshot | Lock clocks at boot |

### Drift & Reachability

The node is currently **unreachable** during discovery scans. The `profile_infra.yaml` status block confirms:

- **Defined state:** active
- **Detected state:** unreachable
- **Drift:** present

When the node comes back online, discovery should re-populate the `detected` roles and services arrays. The RAG knowledge hits (from a prior scan) show all three services running with the Qwen4-35B model loaded, confirming the intended configuration is functional when the node is powered.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all major computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimised for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents to an LLM before generating a response |
| **GGUF** | File format for llama.cpp models; stores weights + metadata in a single (or sharded) file |
| **IQ4_XS** | A quantisation scheme compressing model weights to ~4-bit integers with minimal quality loss |
| **MoE** | Mixture of Experts — architecture where only a subset of parameters activates per token, reducing compute |
| **ctx_size** | Context size — maximum number of tokens the model can "see" in one prompt |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **MAXN** | Maximum Performance power mode on Jetson — unlocks all CPU/GPU clock speeds |
| **nvpmodel** | NVIDIA command-line tool to switch Jetson power modes |
| **jetson_clocks** | NVIDIA utility that pins all clock domains to maximum frequency |
| **nmcli** | Command-line interface for NetworkManager

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:07 AM EST.*
