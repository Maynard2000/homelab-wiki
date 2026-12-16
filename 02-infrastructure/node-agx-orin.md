# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65,536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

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

### Services & Ports

Three services are defined and enabled on `agx-orin`:

| Service | Port | Systemd Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### Loaded Model

The `llama-server` instance runs **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter Mixture-of-Experts model quantized to IQ4_XS format, split across two GGUF shards. This model is tuned for deep architectural reasoning and multi-step strategic analysis.

### Power & Clock Configuration

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clock-locked with `jetson_clocks` to ensure maximum sustained GPU/CPU throughput. A dedicated `jetson-clocks.service` re-applies the clock lock on every boot.

### CUDA Environment

CUDA paths are configured system-wide via `/etc/profile.d/cuda.sh`:

```
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

| Playbook | Role |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | LLM tuning, systemd unit, model path |

**`setup-agx-orin.yml`** performs:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via NetworkManager for Pi-hole DHCP reservation
- Safe apt upgrades + baseline packages (curl, git, htop, tmux, cmake, build-essential, python3-venv)
- CUDA PATH setup
- MAXN power mode + `jetson-clocks.service` creation
- Docker enabled and started

**`tune-agx-architect.yml`** performs:

- Re-applies `nvpmodel -m 0` and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit with:
  - Binary: `/opt/llama.cpp/build/bin/llama-server`
  - Model: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
  - Bind: `0.0.0.0:8080`
  - Context size: **65,536 tokens**
  - Service user: `maynard`

### Systemd Unit: llama-server.service

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target

[Service]
# ExecStart invokes llama-server with model, ctx-size, bind host/port
User=maynard

[Install]
WantedBy=multi-user.target
```

### Network & Connectivity

The node connects via `eno1` Ethernet with DHCP managed by Pi-hole. SSH access uses the standard port defined in inventory. The `llama-server` binds to `0.0.0.0:8080`, making it reachable from other homelab nodes for inference requests.

### Drift & Recovery

Since the node is currently **unreachable** (`drift: present`), any configuration changes must be re-applied via Ansible once connectivity is restored. The defined state in `profile_infra.yaml` is the source of truth — re-running both playbooks will converge the node to its intended configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line designation for high-performance Jetson modules |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; lower power than x86 but increasingly competitive |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **Docker** | Container runtime that packages applications with dependencies into portable images |
| **GGUF** | File format for llama.cpp models; stores quantized weights and metadata |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) reducing model size with minimal quality loss |
| **LLM** | Large Language Model — neural network trained on text for generation/reasoning tasks |
| **MAXN** | Maximum Performance power mode on Jetson; unlocks all CPU/GPU cores at full clocks |
| **MoE** | Mixture-of-Experts — model architecture using multiple sub-networks, activating only relevant ones per token |
| **nGPU** | NVIDIA GPU kernel driver; the accelerator interface on Jetson SoCs |
| **nvpmodel** | NVIDIA command-line tool to set power/thermal profiles on Jetson devices |
| **Pi-hole** | Network-level ad blocker that also acts as DHCP server for the homelab |
| **Qdrant** | Open-source vector similarity search engine used for RAG embeddings storage |
| **RAG** | Retrieval-Augmented Generation — pattern where an LLM queries a knowledge base before answering |
| **SoC** | System on Chip — all computing components integrated onto a single circuit |
| **systemd** | Init system and service manager for Linux; manages unit files for daemons

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:24 AM EST.*
