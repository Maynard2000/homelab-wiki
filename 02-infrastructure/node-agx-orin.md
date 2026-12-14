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
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API backend |
| qdrant | 6333 | `qdrant.service` | Vector database |

The **llama-server** runs the model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` from `/opt/models/UD-IQ4_XS/`, bound to `0.0.0.0:8080` with a context window of **65 536 tokens**. The binary lives at `/opt/llama.cpp/build/bin/llama-server` and runs under the `maynard` user account.

A future **vision-model** service is planned (state: `on-demand`) but has no port or unit assigned yet.

### Power & Clock Configuration

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures clocks are re-applied on every boot after `multi-user.target`.

### CUDA Environment

CUDA paths are set globally via `/etc/profile.d/cuda.sh`:

```
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

### Network

Ethernet interface `eno1` is configured via NetworkManager (`nmcli`) under the connection name **"Wired connection 1"** with DHCP (`method4: auto`). This allows Pi-hole to assign a consistent IP via DHCP reservation.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config |
| `tune-agx-architect.yml` | LLM tuning & service |

**`setup-agx-orin.yml`** performs initial provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up Ethernet via `nmcli` for DHCP reservation
- Runs `apt update` + safe upgrades
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Deploys CUDA profile script
- Sets MAXN power mode and creates `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** configures the inference role:

- Re-applies `nvpmodel -m 0` and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit with the Architect model configuration (Qwen4-35B, 65k context, bind `0.0.0.0:8080`)

### systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (multi-user.target) |
| `llama-server.service` | long-running | Manual/boot |
| `qdrant.service` | long-running | Enabled |
| `raphael-rag.service` | long-running | Enabled |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (API) |
| 8080 | llama-server | HTTP (inference) |

### Drift & Reachability

The node is currently **unreachable** at discovery time (`status.detected: unreachable`). All detected roles and services are empty in `profile_infra.yaml`. The defined intent (three services, two roles) remains the authoritative source. Once the node comes back online, discovery will re-populate detected state and drift should resolve to `none`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module on Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents to an LLM before generating a response |
| **LLM** | Large Language Model — AI model trained on massive text data to generate and reason about language |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform for GPU-accelerated computing |
| **GGUF** | File format for llama.cpp models; stores quantized weights in a single file |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that compresses model weights to reduce memory usage |
| **Context window** | Maximum number of tokens (word-pieces) the model can "see" at once |
| **systemd** | Init system and service manager on Linux; manages startup, dependencies, and restarts |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks) |
| **Docker** | Container platform that packages apps with their dependencies into isolated environments |
| **nmcli** | Command-line tool for controlling NetworkManager (connections, DNS, interfaces) |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses on a network |
| **Pi-hole** | Network-level ad blocker that also acts as

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:43 PM EST.*
