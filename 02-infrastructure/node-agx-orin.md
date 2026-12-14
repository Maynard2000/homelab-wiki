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
| Detected (live) | *(none — node unreachable)* |
| Future (planned) | vision-inference, ml-offload |

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time, so detected roles and services are empty. The defined intent remains authoritative.

---

## Configuration & Components

### Services

Three services run persistently on `agx-orin`, all enabled via systemd:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API backend |
| qdrant | 6333 | `qdrant.service` | Vector database |

A future **vision-model** service is planned (on-demand, port TBD) to leverage the Jetson's camera and CUDA stack.

### Loaded Model

The `llama-server` instance serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF quantised model (IQ4_XS quantisation, UD = Unsloth Dynamic) split across two shards. It runs at **65 536-token context** bound to `0.0.0.0:8080`.

### Power & Clock Configuration

The node is locked to **maximum performance** through two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full clock.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clock locking survives reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for user `maynard` |
| Network | Static DHCP reservation via `nmcli` on `eno1` |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets `PATH` + `LD_LIBRARY_PATH` |
| Power | `nvpmodel -m 0` + `jetson-clocks.service` |
| Docker | Ensured started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

| Task | Detail |
|---|---|
| Power lock | Re-applies `nvpmodel -m 0` + `jetson_clocks` |
| Systemd unit | Deploys `llama-server.service` with full config |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080`, context size 65536 |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server | HTTP (OpenAI-compat) |
| 8002 | raphael-rag | HTTP (REST API) |
| 6333 | qdrant | HTTP (Vector DB) |

### Systemd Unit: `llama-server.service`

The unit is deployed by `tune-agx-architect.yml` with these key properties:

- **Description:** llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
- **After:** `network.target`
- **User:** `maynard`
- **ExecStart:** invokes `llama-server` with model path, bind host/port, and context size variables

### Network Identity

The node connects via `eno1` with a DHCP reservation managed by Pi-hole. SSH access uses the standard port configured in `inventory.json`. The node is **not yet registered** in the IaC inventory (`registered: false`), meaning it requires manual onboarding or a registration playbook run.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line designation for high-performance Jetson modules (Advanced GPU eXperience) |
| **SoC** | System on a Chip — all computing components integrated onto a single circuit |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and GPU programming model |
| **GGUF** | GPT-Generated Unified Format — the standard file format for llama.cpp models |
| **IQ4_XS** | A specific GGUF quantisation level (4-bit, extra-small) that reduces model size with minimal quality loss |
| **UD** | Unsloth Dynamic — a quantisation method by Unsloth that preserves accuracy across layers |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents into an LLM's context for grounded answers |
| **nvgpu** | NVIDIA GPU kernel driver for Tegra/Jetson platforms |
| **nvpmodel** | NVIDIA command-line tool to set power modes on Jetson devices |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum frequency |
| **MAXN** | Maximum Performance power mode (mode 0) on Jetson — all cores active at full speed |
| **nmcli** | Network Manager command-line interface for configuring network connections |
| **oneshot** | A systemd service type for tasks that run once and exit (not a long-running daemon) |
| **RemainAfterExit** | systemd directive keeping a oneshot service in "active" state after it finishes |
| **Drift

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:42 PM EST.*
