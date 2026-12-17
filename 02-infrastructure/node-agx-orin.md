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

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a two-part quantized GGUF model stored at `/opt/models/UD-IQ4_XS/`. The IQ4_XS quantization balances quality and memory footprint for the Jetson's unified memory architecture.

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full clock.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures clocks are re-locked on every boot after `multi-user.target` is reached.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

This playbook performs initial node configuration:

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for user `maynard` via `/etc/sudoers.d/maynard` |
| Network | Configures `Wired connection 1` on `eno1` with DHCP (auto) for Pi-hole reservation |
| Packages | Installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv` |
| CUDA env | Sets `PATH` and `LD_LIBRARY_PATH` in `/etc/profile.d/cuda.sh` |
| Power mode | Runs `nvpmodel -m 0` (MAXN) |
| Clock lock | Deploys and enables `jetson-clocks.service` |
| Docker | Ensures Docker daemon is started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook configures `llama-server` for the Architect (tier-2) role:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

The playbook first ensures MAXN power mode and locked clocks, then deploys the systemd unit file to `/etc/systemd/system/llama-server.service`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (inference) | HTTP |

### Systemd Units Summary

| Unit | Type | Purpose |
|---|---|---|
| `jetson-clocks.service` | oneshot | Lock clocks at boot |
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector database |
| `raphael-rag.service` | long-running | RAG API backend |

### Drift & Remediation

Since `profile_infra.yaml` shows `detected: []` for both roles and services, and `status.detected: unreachable`, the node is currently offline or not responding to discovery probes. The defined intent (all three services enabled, roles active) is authoritative. Once the node comes back online, a discovery refresh should confirm alignment. If drift persists after recovery, re-run `setup-agx-orin.yml` followed by `tune-agx-architect.yml` to reconcile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single die. |
| **GPU** | Graphics Processing Unit — a processor optimized for parallel math workloads like neural network inference. |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents from a vector store into an LLM prompt to improve factual accuracy. |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for quantized language models. |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that reduces model size while preserving reasonable quality. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration. |
| **MAXN** | Maximum Power mode on Jetson — the highest performance power state (`nvpmodel -m 0`). |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum frequency for sustained performance. |
| **systemd** | The init system and service manager

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:20 PM EST.*
