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

A future **vision-model** service is planned (on-demand, port/unit TBD via inventory variables).

### Inference Model

The `llama-server` service loads:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model quantized at IQ4_XS precision, served via llama.cpp with CUDA acceleration. The model is configured with a **65,536-token context window** to support deep multi-step reasoning chains.

### RAG Stack

- **Qdrant** (port 6333) — vector similarity search engine storing embeddings for the knowledge base.
- **raphael-rag** (port 8002) — API layer that orchestrates retrieval-augmented generation, feeding context from Qdrant into the LLM prompt pipeline.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for user `maynard` |
| Network | Static DHCP reservation via `nmcli` on `eno1` |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot, locks max clocks at boot) |
| Docker | Enabled and started |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook configures `llama-server` for the Architect (tier-2) role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65536 |

The playbook also enforces **MAXN power mode** and **locked clocks** via `nvpmodel -m 0` and `jetson_clocks` before deploying the systemd unit.

### Systemd Unit: `llama-server.service`

The deployed unit file:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target

[Service]
# Runs as maynard, executes llama-server with model + ctx flags
# Binds 0.0.0.0:8080

[Install]
WantedBy=multi-user.target
```

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Drift & Reachability

The node is currently **unreachable** during automated discovery. All three services show `detected: []` in `profile_infra.yaml`, meaning no live state is being reported. The defined intent (all services enabled, model loaded) remains the authoritative configuration. Once the node comes back online, discovery should reconcile detected state against defined state and clear drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp for storing quantized model weights |
| **IQ4_XS** | A specific quantization scheme (4-bit, extra-small) that reduces model size while preserving quality |
| **LLM** | Large Language Model — a neural network trained on text that can generate and reason about language |
| **nGPU** | NVIDIA GPU kernel driver interface on Tegra/SoC platforms |
| **nvpmodel** | NVIDIA's command-line tool for setting power/clock profiles on Jetson devices |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/DRAM clocks to maximum frequency for sustained performance |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents/context into an LLM prompt to improve factual accuracy |
| **Qdrant** | Open-source vector similarity search engine used for storing and querying embeddings |
| **systemd** | The init system and service manager on modern Linux; manages unit files for services |
| **oneshot** | A systemd service type for tasks that run once and exit (as opposed to long-running daemons) |
| **Drift** | Discrepancy between defined (desired) state and detected (actual) state in infrastructure-as-code |
| **MAXN** | Maximum Performance mode (mode 0) on Jetson — unlocks all CPU/GPU cores at highest clocks |
| **nmcli** | Network Manager command-line interface for configuring network connections on Linux |
| **Tier-1 / Tier-2**

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:08 PM EST.*
