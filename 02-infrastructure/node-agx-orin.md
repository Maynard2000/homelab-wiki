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

This is a 35B-parameter Mixture-of-Experts model quantized to IQ4_XS format, split across two GGUF shards. The model file resides at `/opt/models/UD-IQ4_XS/` on the node.

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU cores at full clock.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

A dedicated systemd unit (`jetson-clocks.service`) ensures clocks are re-applied on every boot.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

This playbook performs initial node configuration:

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | Ethernet `eno1` via `nmcli`, DHCP reservation through Pi-hole |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets `PATH` and `LD_LIBRARY_PATH` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) |
| Docker | Ensures `docker` service is started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook configures `llama-server` for the Architect (tier-2) role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |

The playbook first locks power/clocks (`nvpmodel -m 0`, `jetson_clocks`), then deploys the systemd unit file to `/etc/systemd/system/llama-server.service`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

### Systemd Units Summary

| Unit | Type | Purpose |
|---|---|---|
| `jetson-clocks.service` | oneshot | Lock clocks at boot |
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector database |
| `raphael-rag.service` | long-running | RAG retrieval API |

### Drift & Remediation

The node is currently **unreachable** at discovery time (`detected: unreachable`). When connectivity is restored, re-run discovery to reconcile detected state against defined intent. The `tune-agx-architect.yml` playbook is idempotent and safe to re-apply after any node rebuild or OS reinstall.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line designation for high-performance Jetson embedded modules (Advanced GPU eXperience). |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **Docker** | A platform for building, running, and managing containers — lightweight, isolated processes sharing the host kernel. |
| **GGUF** | A binary file format for storing model weights used by llama.cpp; supports quantization and memory-mapped loading. |
| **IQ4_XS** | An extreme quantization scheme (4-bit, extra-small) that reduces model size at the cost of minor accuracy loss. |
| **LLM** | Large Language Model — a neural network trained on text to generate and reason about language. |
| **MAXN** | Maximum Performance power mode on Jetson devices; unlocks all CPU/GPU cores at full clock speed. |
| **MoE** | Mixture-of-Experts — an architecture where only a subset of model parameters ("experts") activate per token, reducing compute while maintaining capacity. |
| **nGPU** | NVIDIA GPU kernel driver; the `nvgpu` accelerator designation indicates the Jetson's integrated GPU. |
| **nmcli** | Command-line tool for controlling NetworkManager (network connections, DNS, interfaces). |
|

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:46 PM EST.*
