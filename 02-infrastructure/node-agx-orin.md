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
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned in on-demand mode (port and unit TBD via inventory variables).

### Loaded Model

The `llama-server` instance runs:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a **quantized** (IQ4_XS) split-GGUF model served from `/opt/models/UD-IQ4_XS/`. The `tune-agx-architect.yml` playbook configures it with:

- **Context size:** 65 536 tokens
- **Bind:** `0.0.0.0:8080` (all interfaces)
- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Service user:** `maynard`

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full clock.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) and re-applied idempotently by the `tune-agx-architect.yml` playbook.

---

## Deployment & Wiring

### Baseline Setup (`setup-agx-orin.yml`)

The initial provisioning playbook configures:

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | Ethernet `eno1` via NM "Wired connection 1", DHCP |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power mode | `nvpmodel -m 0` + `jetson_clocks` systemd unit |
| Docker | Started and enabled |

### Architect Tuning (`tune-agx-architect.yml`)

This playbook deploys the **production systemd unit** for `llama-server` with the Architect role configuration. It:

1. Ensures MAXN power mode and locked clocks (idempotent shell).
2. Writes `/etc/systemd/system/llama-server.service` with the full unit definition (description: "llama.cpp CUDA Inference Server — AGX Orin Qwen4-35B Architect").
3. Binds to `0.0.0.0:8080` with 65 536-token context.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Systemd Units

| Unit file | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (multi-user.target) |
| `llama-server.service` | long-running | Manual/enable |
| `qdrant.service` | long-running | Enabled at boot |
| `raphael-rag.service` | long-running | Enabled at boot |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module on Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents to an LLM before generation |
| **GGUF** | File format for llama.cpp models; stores weights + metadata in a single file |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that compresses model weights to save memory |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **MAXN** | Maximum Power Mode on Jetson — unlocks all cores at full clock speed |
| **nvpmodel** | NVIDIA command-line tool to set Jetson power mode profiles |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum frequency |
| **systemd** | Init system and service manager on Linux; manages unit files for services |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks) |
| **Docker** | Container runtime that packages apps into isolated containers with dependencies |
| **NM / nmcli** | NetworkManager / its CLI tool — manages network connections on Linux |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices |
| **Drift** | Mismatch between defined intent (desired state) and detected reality (actual state) |
| **Tier-1 / Tier-2** | Homelab inference hierarchy: tier-1 = fast/small model, tier-

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:30 PM EST.*
