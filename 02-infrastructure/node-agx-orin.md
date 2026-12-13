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

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | qdrant.service | running |
| raphael-rag | 8002 | raphael-rag.service | running |
| llama-server | 8080 | llama-server.service | running |

The **llama-server** instance is loaded with `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, a quantized GGUF model split across two shards. A future **vision-model** service is planned (on-demand state) but not yet deployed.

### Inference Stack

The `llama-server` binary lives at `/opt/llama.cpp/build/bin/llama-server` and is configured via the `tune-agx-architect.yml` Ansible playbook. Key parameters:

- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080` (all interfaces)
- **Context size:** 65 536 tokens
- **Service user:** `maynard`

### Power & Performance

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `jetson_clocks` after `multi-user.target`.
2. **Playbook enforcement** — `tune-agx-architect.yml` re-applies `nvpmodel -m 0` and `jetson_clocks` on every tuning run.

### Network Configuration

Static IP is assigned via NetworkManager (`nmcli`) on interface `eno1`:

| Setting | Value |
|---|---|
| IP address | 192.168.1.128/24 |
| Gateway | 192.168.1.1 |
| DNS | 192.168.1.2, 1.1.1.1 |
| Connection name | Wired connection 1 |

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**`setup-agx-orin.yml`** — Baseline provisioning:

- Configures passwordless sudo for user `maynard`
- Sets static IPv4 via `nmcli`
- Updates apt cache and applies safe upgrades
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment (`/etc/profile.d/cuda.sh` — sets `PATH` and `LD_LIBRARY_PATH`)
- Sets Jetson power mode to MAXN
- Creates and enables `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** — Role-specific tuning:

- Re-applies MAXN power mode and locked clocks
- Deploys the `llama-server.service` systemd unit with Architect-role parameters (model path, context size, bind address)

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| jetson-clocks.service | oneshot | Lock clocks at boot |
| llama-server.service | long-running | CUDA inference server |
| qdrant.service | long-running | Vector database |
| raphael-rag.service | long-running | RAG API backend |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector store) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

### Drift Status

Defined state, detected state, and future state all report **active** with **zero drift**. The node is fully aligned with its intended configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-end Jetson module targeting edge AI workloads with unified memory and GPU acceleration |
| **aarch64** | 64-bit ARM architecture; the CPU instruction set used by the Jetson AGX Orin |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **GGUF** | A binary file format for storing quantized large language models, used by llama.cpp |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface on Tegra/Jetson platforms |
| **nvpmodel** | NVIDIA command-line tool to switch power modes on Jetson devices (mode 0 = MAXN) |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to their maximum frequencies |
| **MAXN** | Maximum performance power mode on Jetson — all cores and GPU run at peak clock |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an LLM prompt for grounded answers |
| **Qdrant** | An open-source vector database used for storing and querying embeddings |
| **llama-server** | The HTTP server binary from llama.cpp that serves GGUF models via an OpenAI-compatible API |
| **nmcli** | Command-line interface for NetworkManager, used to configure network connections on Linux |
| **systemd** | The init system and service manager on modern Linux; manages unit files for services |
| **oneshot** | A systemd service type that runs a single command and exits (used for boot-time

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:17 AM EST.*
