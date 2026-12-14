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
| llama-server | 8080 | `llama-server.service` | LLM inference (Qwen4-35B) |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API backend |
| qdrant | 6333 | `qdrant.service` | Vector database |

A future **vision-model** service is planned (on-demand, port TBD).

### Loaded Model

The `llama-server` instance serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a quantized (IQ4_XS) split-GGUF variant of the Qwen4-35B-A3B model, configured at **65 536 tokens** of context via the `tune-agx-architect.yml` playbook.

### Power & Performance Tuning

The node is locked to **MAXN power mode** (mode 0) with `jetson_clocks` applied at boot. A dedicated `jetson-clocks.service` systemd unit ensures maximum CPU/GPU clock speeds persist across reboots:

```ini
[Unit]
Description=Lock Jetson AGX Orin clocks to maximum performance
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/usr/bin/jetson_clocks
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

---

## Deployment & Wiring

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The initial provisioning playbook configures the node from a fresh state:

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | Ethernet `eno1` via `nmcli`, DHCP reservation |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` oneshot at boot |
| Docker | Started and enabled |

### Architect Tuning Playbook (`tune-agx-architect.yml`)

This playbook reconfigures `llama-server` specifically for the tier-2 deep-strategist role:

| Variable | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65 536 |
| Service user | `maynard` |

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` to guarantee peak performance before deploying the updated systemd unit.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Drift & Registration

The node is currently **not registered** (`registered: false`) in the IaC inventory and reports **unreachable** during discovery. This means Ansible playbooks targeting `agx-orin` will fail until the node is powered on and reachable over SSH. Once online, re-running discovery will populate detected roles and services, and drift should resolve to `none` if the live state matches defined intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant context before generating a response, improving factual accuracy. |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single board. |
| **GPU** | Graphics Processing Unit — a parallel processor optimized for math-heavy workloads like neural network inference. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and API for general-purpose GPU computing. |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized language models used by llama.cpp. |
| **IQ4_XS** | A specific quantization scheme (4-bit extra-small) that reduces model size at the cost of minor precision loss. |
| **MAXN** | Maximum Performance power mode on Jetson devices — unlocks all CPU/GPU cores at maximum clock speed. |
| **nvpmodel** | NVIDIA power-model utility — switches the Jetson between predefined power/performance profiles. |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to their maximum frequencies for consistent peak performance. |
| **systemd** | The init system and service manager on Linux — handles boot, service lifecycle, and dependencies. |
| **Docker** | A container platform that packages applications with their dependencies into portable, isolated containers. |
| **nmcli** | Network Manager command-line interface — used to configure network connections on Linux. |
| **Drift** | A mismatch between defined intent (what the config says should exist) and detected reality (what's actually running). |
| **Tier-2 deep strategist** | The homelab's role designation for the node handling complex,

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:26 PM EST.*
