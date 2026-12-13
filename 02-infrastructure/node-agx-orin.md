# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG pipeline** (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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
| Detected (live) | tier-2-deep-strategist, edge-ai-worker |
| Future (planned) | vision-inference, ml-offload |

No drift exists between defined and detected state — the node matches its intended configuration exactly.

---

## Configuration & Components

### Services

Three services run persistently on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit File | State |
|---|---|---|---|
| qdrant | 6333 | qdrant.service | running |
| raphael-rag | 8002 | raphael-rag.service | running |
| llama-server | 8080 | llama-server.service | running |

A future **vision-model** service is planned (on-demand state) but not yet deployed.

### Loaded Model

The `llama-server` instance on port 8080 serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model quantised to IQ4_XS precision, split across two shards. The model runs at **65 536-token context** (set via `--ctx-size 65536` in the tuning playbook).

### Power & Performance Tuning

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated systemd unit (`jetson-clocks.service`) ensures clocks are re-applied on every boot.

---

## Deployment & Wiring

### Network Configuration

| Parameter | Value |
|---|---|
| Static IP | 192.168.1.128/24 |
| Gateway | 192.168.1.1 |
| DNS | 192.168.1.2, 1.1.1.1 |
| Interface | eno1 ("Wired connection 1") |

Network is configured via NetworkManager (`nmcli`) through the baseline Ansible playbook.

### Ansible Playbooks

Two playbooks manage this node:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

- Configures passwordless sudo for user `maynard`
- Sets static IPv4 on `eno1`
- Installs baseline packages: curl, git, htop, tmux, cmake, build-essential, python3-venv
- Configures CUDA environment variables in `/etc/profile.d/cuda.sh`
- Sets Jetson power mode to MAXN
- Creates `jetson-clocks.service` for persistent clock locking
- Ensures Docker is started and enabled

**2. `tune-agx-architect.yml` — Inference Role Tuning**

- Re-applies MAXN power mode and locked clocks
- Deploys the `llama-server.service` systemd unit configured for the Architect role
- Binds to `0.0.0.0:8080` with 65 536-token context
- Model path: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- Binary path: `/opt/llama.cpp/build/bin/llama-server`
- Service user: `maynard`

### Systemd Unit: llama-server.service

The deployed unit file:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target

[Service]
Type=simple
User=maynard
ExecStart=/opt/llama.cpp/build/bin/llama-server \
  --model /opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf \
  --host 0.0.0.0 --port 8080 --ctx-size 65536

[Install]
WantedBy=multi-user.target
```

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (OpenAI-compat) |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all core computing components integrated onto a single circuit |
| **GPU** | Graphics Processing Unit — parallel processor optimised for AI/tensor workloads |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; lower power than x86 but increasingly capable |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for quantised LLMs |
| **IQ4_XS** | A GGUF quantisation level (4-bit, extra-small) balancing model quality vs memory |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents into an LLM prompt |
| **Qdrant** | Open-source vector database used for semantic similarity search in RAG pipelines |
| **nvpmodel** | NVIDIA power-model utility — selects predefined power/clock profiles on Jetson devices |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/EMC clocks to maximum for consistent performance |
| **MAXN** | Maximum Performance power mode (mode 0) on Jetson — all cores and GPU at full clock |
| **systemd** | Init system and service manager for Linux; manages unit files for daemon lifecycle |
| **nmcli** | NetworkManager command-line interface — configures network connections on Linux |
| **Docker** | Container runtime — packages applications with dependencies into portable containers |
| **Ansible** | Declarative automation tool — configures servers via YAML playbooks over SSH |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:06 AM EST.*
