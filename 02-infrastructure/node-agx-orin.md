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
| llama-server | 8080 | llama-server.service | enabled |
| raphael-rag | 8002 | raphael-rag.service | enabled |
| qdrant | 6333 | qdrant.service | enabled |

A future **vision-model** service is planned (on-demand, port TBD via inventory).

### Inference Model

The `llama-server` instance runs:

- **Model:** `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Quantization:** UD-IQ4_XS (two-shard GGUF split)
- **Context window:** 65,536 tokens
- **Bind:** `0.0.0.0:8080` (all interfaces)
- **Binary path:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/`

### Power & Performance Tuning

The node is locked to maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum performance, all CPU/GPU cores active).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) and re-applied by the `tune-agx-architect.yml` playbook before model deployment.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | `nmcli` configures `eno1` as "Wired connection 1" (DHCP) |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot at boot) |
| Docker | Ensures `docker.service` is started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

| Task | Detail |
|---|---|
| Power + clocks | Re-applies `nvpmodel -m 0` and `jetson_clocks` |
| systemd unit | Deploys `llama-server.service` to `/etc/systemd/system/` |
| Service user | `maynard` |
| Model | Qwen4-35B-A3B, 65k context, bound to `0.0.0.0:8080` |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector DB) | HTTP/gRPC |

### Systemd Units

| Unit file | Type | Purpose |
|---|---|---|
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector similarity store |
| `raphael-rag.service` | long-running | RAG retrieval API |
| `jetson-clocks.service` | oneshot | Lock clocks at boot |

### Drift & Recovery

The node is currently **unreachable** (`detected: unreachable`, `drift: present`). When connectivity is restored, re-run both playbooks to reconcile defined intent with live state. The `tune-agx-architect.yml` playbook is idempotent and safe to re-apply.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules (Advanced GPU eXperience). |
| **ARM64 / aarch64** | A 64-bit processor architecture originally designed for mobile/embedded devices; the Jetson uses this instead of x86. |
| **CUDA** | NVIDIA's parallel computing platform and API that lets GPUs accelerate general-purpose computation (AI, physics, etc.). |
| **GGUF** | A file format for storing large language models optimized for CPU/GPU inference with the llama.cpp framework. |
| **UD-IQ4_XS** | A specific quantization scheme (4-bit importance-weighted) that compresses a model while preserving quality; "UD" = Unsloth Dynamic. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before answering, improving factual accuracy. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings. |
| **nvpmodel** | NVIDIA's command-line tool for setting power modes on Jetson devices (controls CPU/GPU core availability and voltage). |
| **jetson_clocks** | A Jetson utility that pins CPU, GPU, and EMC (memory controller) clocks to their maximum values for consistent peak performance. |
| **MAXN** | The highest power mode on Jetson AGX Orin (mode 0), enabling all CPU cores and maximum GPU frequency. |
| **systemd** | The init system

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:44 PM EST.*
