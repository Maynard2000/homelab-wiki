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

| Service | Port | Systemd Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned on-demand but not yet provisioned.

### Loaded Model

The `llama-server` instance runs **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter Mixture-of-Experts model quantised to IQ4_XS format, split across two GGUF shards. The model path on disk is `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.

### Power & Clock Configuration

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clocks are re-applied after every reboot. The tuning playbook `tune-agx-architect.yml` also enforces this at the start of each run, making power configuration idempotent.

### CUDA Environment

CUDA paths are injected system-wide via `/etc/profile.d/cuda.sh`:

```
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

This ensures all users and systemd units inherit correct CUDA library resolution without per-unit environment hacks.

---

## Deployment & Wiring

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The baseline Ansible playbook performs initial provisioning:

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for `maynard` user |
| Network | Ethernet `eno1` via `nmcli`, DHCP reservation |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA PATH | `/etc/profile.d/cuda.sh` deployed |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` created & enabled |
| Docker | Service started and enabled |

### Architect Tuning Playbook (`tune-agx-architect.yml`)

This playbook reconfigures `llama-server` specifically for the Architect (tier-2 deep strategist) role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model | `Qwen4-35B-A3B-UD-IQ4_XS` (2-shard GGUF) |
| Bind | `0.0.0.0:8080` |
| Context size | 65 536 tokens |

The playbook deploys a fresh systemd unit to `/etc/systemd/system/llama-server.service` with `After=network.target`, ensuring the inference server starts only after networking is available.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Drift & Registration

The node is currently **not registered** (`registered: false`) in the IaC inventory and reports **unreachable** at discovery time. When online, the RAG knowledge hits confirm all three services running with the Qwen4-35B model loaded. The defined intent in `profile_infra.yaml` remains the authoritative source until detection reconciles.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before answering, grounding responses in real data. |
| **GGUF** | A file format for storing quantised LLM weights, designed for use with llama.cpp. |
| **IQ4_XS** | A quantisation scheme (4-bit, extra-small) that compresses model weights significantly while preserving reasonable quality. |
| **MoE** | Mixture-of-Experts — an architecture where only a subset of "expert" sub-networks activate per token, giving large total parameters with lower per-token compute. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **nvgpu** | NVIDIA's kernel-mode GPU driver interface on Tegra/ARM platforms. |
| **nvpmodel** | NVIDIA command-line tool to switch power modes on Jetson devices (0 = MAXN, maximum performance). |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to their maximum frequencies for sustained peak performance. |
| **MAXN** | The highest power mode on Jetson AGX Orin — all cores and GPU run at maximum clock. |
| **systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart. |
| **oneshot** | A systemd service type for tasks that run once and exit (as opposed to long-running daemons). |
| **Ansible playbook** | A YAML file

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:13 PM EST.*
