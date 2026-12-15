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

| Service | Port | Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned (on-demand, port TBD).

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a **quantized** (IQ4_XS) variant of the Qwen4-35B-A3B model, split across two GGUF shards. The model path on disk is `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.

### Power & Clock Configuration

The node runs at **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic throttling.

A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking persists across reboots:

```ini
[Unit]
Description=Lock Jetson AGX Orin clocks to maximum performance
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/usr/bin/jetson_clocks
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

### CUDA Environment

CUDA paths are configured via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

This ensures all shells and services can locate CUDA binaries and shared libraries without manual intervention.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for user `maynard` |
| Network | Static DHCP reservation via `nmcli` on `eno1` |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA | PATH + LD_LIBRARY_PATH in `/etc/profile.d/cuda.sh` |
| Power | `nvpmodel -m 0` + `jetson_clocks` systemd unit |
| Docker | Service started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook deploys the **llama-server** systemd unit configured for the Architect role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65 536 tokens |

The playbook also re-applies MAXN power mode and `jetson_clocks` before deploying the unit file to `/etc/systemd/system/llama-server.service`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Drift & Reachability

The node is currently **unreachable** at discovery time (`detected: unreachable`). This means:

- No live role or service detection is occurring.
- The `defined` state in `profile_infra.yaml` is the authoritative source of truth.
- Remediation requires network or power investigation before the next discovery cycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all major computing components integrated onto a single circuit |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module used on Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents into an LLM prompt to improve accuracy |
| **GGUF** | GPT-Generated Unified Format — file format for storing quantized LLM weights used by llama.cpp |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that reduces model size at the cost of minor quality loss |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU programming |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **nmcli** | Network Manager command-line interface — used to configure network connections on Ubuntu/JetPack |
| **MAXN** | Maximum Power mode (mode 0) on Jetson — unlocks all CPU/GPU cores at full clock speed |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:47 PM EST.*
