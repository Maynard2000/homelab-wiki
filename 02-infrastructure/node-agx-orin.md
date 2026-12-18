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

| Service | Port | Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned (on-demand state) but not yet provisioned.

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to 4-bit using the UD-IQ4_XS scheme. The model is split across two GGUF shards (`00001-of-00002`), with the primary shard stored at:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

Context window is set to **65,536 tokens**, enabling deep multi-step reasoning. The server binds to `0.0.0.0:8080` for network-wide access.

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`.
2. **Playbook enforcement** — the `tune-agx-architect.yml` playbook re-applies `nvpmodel -m 0` and `jetson_clocks` on each run.

### CUDA Environment

CUDA paths are configured system-wide via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config |
| `tune-agx-architect.yml` | Inference tuning |

**`setup-agx-orin.yml`** performs initial provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up `Wired connection 1` (interface `eno1`) via DHCP for Pi-hole reservation
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Applies CUDA environment profile
- Sets MAXN power mode and creates the `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** configures the inference role:

- Locks power mode and clocks (idempotent)
- Deploys the `llama-server.service` systemd unit with the Architect model configuration

### Systemd Unit: llama-server

The deployed unit file at `/etc/systemd/system/llama-server.service`:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target

[Service]
# Runs llama-server binary with model, context, and bind config
ExecStart=/opt/llama.cpp/build/bin/llama-server \
  --model /opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf \
  --ctx-size 65536 --host 0.0.0.0 --port 8080

[Install]
WantedBy=multi-user.target
```

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP/gRPC |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

### Key Paths

| Path | Contents |
|---|---|
| `/opt/llama.cpp/build/bin/llama-server` | Inference binary |
| `/opt/models/UD-IQ4_XS/` | Model shards |
| `/etc/systemd/system/llama-server.service` | Service unit |
| `/etc/systemd/system/jetson-clocks.service` | Clock lock unit |
| `/etc/profile.d/cuda.sh` | CUDA env vars |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line designation for high-performance embedded Jetson modules |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **GGUF** | GPT-Generated Unified Format — a binary file format for storing quantized LLM weights used by llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math workloads |
| **LLM** | Large Language Model — a neural network trained on text data for generation and reasoning |
| **MAXN** | Maximum Performance power mode on Jetson devices (mode 0), unlocking all CPU/GPU cores at full clock |
| **nvgpu** | NVIDIA GPU driver/kernel module for Tegra-based SoCs |
| **nvpmodel** | NVIDIA power model CLI tool for setting Jetson power/clock profiles |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:46 PM EST.*
