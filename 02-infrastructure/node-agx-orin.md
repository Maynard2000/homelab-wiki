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

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS** — a 35-billion-parameter model quantized to UD-IQ4_XS format, split across two GGUF shards (`-00001-of-00002`). The model path is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

Context window is set to **65,536 tokens**, enabling deep multi-step reasoning. The server binds to `0.0.0.0:8080` for network-wide access.

### Power & Performance Tuning

The node runs at maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU/GPU/EMC frequencies to their maximum values, preventing dynamic downclocking.

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clocks are locked at every boot.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | `nmcli` configures `eno1` via DHCP (Wired connection 1) |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA paths | `/etc/profile.d/cuda.sh` sets `PATH` and `LD_LIBRARY_PATH` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` created and enabled |
| Docker | Started and enabled |

**2. `tune-agx-architect.yml` — Inference Tuning**

| Task | Detail |
|---|---|
| Power lock | Runs `nvpmodel -m 0` + `jetson_clocks` |
| Systemd unit | Deploys `llama-server.service` to `/etc/systemd/system/` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model | Qwen4-35B-A3B-UD-IQ4_XS (shard 1 of 2) |
| Bind | `0.0.0.0:8080`, context 65536 |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant vector DB | HTTP/gRPC |
| 8002 | raphael-rag API | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector similarity store |
| `raphael-rag.service` | long-running | RAG API backend |
| `jetson-clocks.service` | oneshot | Lock clocks at boot |

### Drift & Recovery

The node is currently **unreachable** (`detected: unreachable`, `drift: present`). When it comes back online, re-run both playbooks to reconcile state. The `profile_infra.yaml` defined intent is authoritative — no manual overrides needed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance embedded Jetson modules |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; lower power than x86 but increasingly capable |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **Docker** | Container runtime that packages apps with their dependencies into isolated containers |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **GGUF** | File format for storing llama.cpp models; supports quantization and metadata |
| **GPU** | Graphics Processing Unit — massively parallel processor ideal for AI inference |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface on Jetson platforms |
| **nvpmodel** | NVIDIA command-line tool to set power/clock profiles on Jetson devices |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved knowledge |
| **SoC** | System on a Chip — all core computing components integrated onto one chip |
| **systemd** | Init system and service manager used by most modern Linux distributions |
| **UD-IQ4_XS** | Ultra-dense 4-bit quantization format with extra-small block size; compresses model weights significantly |
| **jetson_clocks** | NVIDIA utility that pins CPU/GPU/EMC clocks to maximum for sustained performance |
| **nmcli** | Command-line interface for NetworkManager

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:43 AM EST.*
