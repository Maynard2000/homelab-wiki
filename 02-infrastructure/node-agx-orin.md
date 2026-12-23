# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves the homelab as the **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag [API](/glossary#api) — serving as both an inference engine and a knowledge-retrieval backend. [Future](/glossary#future) planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: none` — all defined services are detected as running and match intent.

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

---

## Configuration & Components

### Services

Three systemd-managed services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

The loaded model on port 8080 is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, served from `/opt/models/UD-IQ4_XS/`.

### llama-server (Architect Role)

The `tune-agx-architect.yml` playbook configures `llama-server` as the deep-reasoning engine:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080`
- **Context size:** 65,536 tokens
- **Service user:** `maynard`

The playbook also locks hardware clocks to maximum performance via `nvpmodel -m 0` (MAXN power mode) and `jetson_clocks` before deploying the systemd unit.

### Baseline Setup

The `setup-agx-orin.yml` playbook handles initial provisioning:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via NetworkManager for DHCP reservation through Pi-hole
- CUDA environment variables set in `/etc/profile.d/cuda.sh` (`PATH` and `LD_LIBRARY_PATH`)
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Docker service enabled and started
- A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) locks CPU/GPU clocks at boot

---

## Deployment & Wiring

### Ports

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference API |
| 8002 | raphael-rag | RAG knowledge API |
| 6333 | qdrant | Vector database |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | enabled at boot |
| `raphael-rag.service` | long-running | enabled at boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS, network, CUDA, Docker |
| `tune-agx-architect.yml` | Power mode, clocks, llama-server unit |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation). The tune playbook deploys the systemd unit file to `/etc/systemd/system/llama-server.service` with mode `0644`.

### Drift Detection

`profile_infra.yaml` compares defined intent against detected reality. All three services match — defined state is `enabled`, detected state is `running`, and the loaded model string confirms the correct GGUF shard is active. No drift exists.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ARM64 / aarch64** | A CPU architecture using 64-bit ARM instructions, common in embedded and mobile devices. |
| **SoC** | System on a Chip — all core computing components integrated onto a single circuit. |
| **GPU** | Graphics Processing Unit — a processor optimized for parallel math, also used for AI inference. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform for GPU-accelerated computing. |
| **GGUF** | A file format for storing quantized large language models, designed for the llama.cpp ecosystem. |
| **UD-IQ4_XS** | An ultra-dense 4-bit quantization scheme that reduces model size while preserving quality. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents into an LLM prompt to improve accuracy. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for RAG. |
| **systemd** | The init system and service manager on most modern Linux distributions. |
| **Docker** | A platform for running applications in isolated containers. |
| **nvpmodel** | NVIDIA's command-line tool to set power/clock modes on Jetson devices. |
| **jetson_clocks** | A Jetson utility that locks CPU, GPU, and memory clocks at their maximum frequency. |
| **MAXN** | The highest performance power mode on Jetson AGX Orin (mode 0). |
| **Drift** | A mismatch between declared intent (defined) and observed reality (detected) in infrastructure. |
| **oneshot** | A systemd service type that runs once and exits, rather than staying resident. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without a password prompt. |
| **NetworkManager / nmcli** | The default Linux network configuration tool and its command-line interface. |
| **Pi-hole** | A network-level ad blocker that also acts as a DHCP server and DNS sinkhole. |
| **Context size** | The maximum number of tokens (word fragments

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:11 PM EST.*
