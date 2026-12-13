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
| qdrant | 6333 | qdrant.service | enabled / running |
| raphael-rag | 8002 | raphael-rag.service | enabled / running |
| llama-server | 8080 | llama-server.service | enabled / running |

A future **vision-model** service is planned (on-demand, port TBD) to support the vision-inference role.

### Loaded Model

The `llama-server` instance serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a two-part GGUF model stored at `/opt/models/UD-IQ4_XS/`, quantised to IQ4_XS precision for efficient GPU memory usage on the Orin's unified memory architecture.

### Network Configuration

The node is configured with a static IP via NetworkManager:

| Setting | Value |
|---|---|
| Static IP | 192.168.1.128/24 |
| Gateway | 192.168.1.1 |
| DNS | 192.168.1.2, 1.1.1.1 |
| Interface | eno1 ("Wired connection 1") |

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum via `jetson_clocks`. A dedicated `jetson-clocks.service` ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml`** — Baseline provisioning:

- Configures passwordless sudo for user `maynard`
- Sets static IPv4 via `nmcli` on `eno1`
- Updates apt cache and applies safe upgrades
- Installs baseline packages: curl, git, htop, tmux, cmake, build-essential, python3-venv
- Configures CUDA PATH and LD_LIBRARY_PATH in `/etc/profile.d/cuda.sh`
- Sets Jetson power mode to MAXN (`nvpmodel -m 0`)
- Creates and enables `jetson-clocks.service` for boot-time clock locking
- Ensures Docker is started and enabled

**2. `tune-agx-architect.yml`** — Role-specific tuning:

- Locks MAXN power mode and clocks (idempotent re-application)
- Deploys the `llama-server.service` systemd unit configured for the Architect role with:
  - Binary: `/opt/llama.cpp/build/bin/llama-server`
  - Model: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
  - Bind: `0.0.0.0:8080`
  - Context size: 65 536 tokens
  - Service user: `maynard`

### Systemd Unit: llama-server.service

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

### Drift Status

| State | Value |
|---|---|
| Defined | active |
| Detected | active |
| Drift | none |

The node is fully aligned with its declared intent — no remediation required.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC module targeting edge AI and robotics workloads |
| **aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **GGUF** | A binary file format for storing large language models, optimised for use with llama.cpp |
| **IQ4_XS** | A quantisation scheme (4-bit, extra-small) that reduces model memory footprint with minimal quality loss |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents from a vector store into an LLM's context to improve factual accuracy |
| **Qdrant** | An open-source vector similarity search engine used to store and query document embeddings |
| **nvgpu** | The NVIDIA GPU kernel driver on Tegra/Jetson platforms |
| **MAXN** | The highest power mode on Jetson devices, unlocking all CPU/GPU cores at maximum frequency |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to their maximum supported frequencies for deterministic performance |
| **nvpmodel** | NVIDIA command-line tool to switch between predefined power modes on Jetson hardware |
| **systemd** | The init

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:06 AM EST.*
