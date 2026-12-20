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

| Service | Port | Systemd Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter model quantized to UD-IQ4_XS format, split across two GGUF shards. The model path on disk is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binary lives at `/opt/llama.cpp/build/bin/llama-server` and binds to `0.0.0.0:8080` with a **65,536-token context window**, optimized for deep multi-step reasoning rather than fast code completion.

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0) with locked clocks via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`, ensuring maximum CPU/GPU clocks from boot.
2. **Ansible playbook** (`tune-agx-architect.yml`) — re-applies `nvpmodel -m 0` and `jetson_clocks` whenever the architect tuning playbook runs, guaranteeing consistent performance.

### CUDA Environment

CUDA paths are configured globally via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

This ensures all users and services can locate CUDA binaries and shared libraries without per-service configuration.

---

## Deployment & Wiring

### Network Configuration

The node uses **Wired connection 1** on interface `eno1` with DHCP (method4: auto). A Pi-hole DHCP reservation ensures a stable IP assignment. The connection is managed via `nmcli` (NetworkManager CLI).

### Baseline Setup Playbook

The `setup-agx-orin.yml` Ansible playbook performs initial provisioning:

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for user `maynard` |
| Network | DHCP on `eno1` via nmcli |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA | PATH/LD_LIBRARY_PATH in `/etc/profile.d/cuda.sh` |
| Power | `nvpmodel -m 0` (MAXN mode) |
| Clocks | `jetson-clocks.service` oneshot at boot |
| Docker | Started and enabled |

### Architect Tuning Playbook

The `tune-agx-architect.yml` playbook deploys the production `llama-server.service` systemd unit:

- **Host:** `agx-orin`
- **Service user:** `maynard`
- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080`
- **Context size:** 65,536 tokens
- **Unit file:** `/etc/systemd/system/llama-server.service`

The playbook also re-applies MAXN power mode and locked clocks before deploying the unit.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector DB (RAG store) |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (Qwen4-35B) |

### Drift & Recovery

Current drift status is **present** — the node is unreachable at discovery time. When the node comes back online, discovery will re-populate the `detected` fields in `profile_infra.yaml`. If services are not running, re-run `tune-agx-architect.yml` to redeploy the systemd unit and confirm all three services start.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all major computing components integrated onto a single chip |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module on Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents to an LLM before generating a response |
| **GGUF** | GPT-Generated Unified Format — file format for storing quantized LLM weights used by llama.cpp |
| **UD-IQ4_XS** | Ultra-Dense 4-bit quantization with extra-small precision — a compression scheme reducing model size while preserving quality |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and API for GPU-accelerated computing |
| **LLM** | Large Language Model — AI model trained on vast text data to generate and reason about language |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:30 AM EST.*
