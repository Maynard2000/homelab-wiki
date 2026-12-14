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

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned (on-demand state) but not yet provisioned.

### Loaded Model

The `llama-server` instance runs:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter Mixture-of-Experts model quantised to IQ4_XS, split across two GGUF shards. It is served at **65 536 tokens** of context via the tuning playbook.

### Power & Clock Configuration

The node is locked to **MAXN power mode** (mode 0) with `jetson_clocks` applied at boot via a dedicated `jetson-clocks.service` oneshot unit. This ensures the Orin GPU and CPU run at maximum frequency for inference workloads, eliminating dynamic throttling.

---

## Deployment & Wiring

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The initial provisioning playbook configures the node from a fresh state:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Network** — Ethernet interface `eno1` set to DHCP via NetworkManager connection "Wired connection 1" (Pi-hole handles IP reservation)
3. **Packages** — installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
4. **CUDA environment** — `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
5. **Power** — `nvpmodel -m 0` (MAXN) + `jetson-clocks.service` for persistent clock locking
6. **Docker** — started and enabled

### Tuning Playbook (`tune-agx-architect.yml`)

This playbook reconfigures `llama-server` specifically for the Architect (tier-2) role:

| Variable | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65536 |
| Service user | `maynard` |

It also re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying the updated systemd unit.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP/gRPC |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (`multi-user.target`) |
| `llama-server.service` | long-running | Boot (after network) |
| `qdrant.service` | long-running | Boot |
| `raphael-rag.service` | long-running | Boot |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance Jetson embedded modules |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and GPU programming model |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses on a network |
| **GGUF** | A binary file format for storing quantised large language models, used by llama.cpp |
| **IQ4_XS** | An extreme 4-bit quantisation scheme in llama.cpp that reduces model size with minimal quality loss |
| **LD_LIBRARY_PATH** | Environment variable telling the dynamic linker where to find shared libraries |
| **MAXN** | Maximum Performance mode on Jetson devices — unlocks all CPU/GPU cores at highest clocks |
| **MoE** | Mixture-of-Experts — a model architecture where only a subset of parameters activate per token, reducing compute |
| **nvgpu** | NVIDIA GPU kernel driver; the accelerator interface on Jetson SoCs |
| **nvpmodel** | NVIDIA command-line tool to set power/clock modes on Jetson hardware |
| **Pi-hole** | Network-level ad blocker that also acts as a DHCP server (handles IP reservations here) |
| **Qdrant** | An open-source vector similarity search engine used for RAG retrieval |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents to an LLM to improve accuracy |
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board/chip |
| **systemd** | The init system and service manager on Linux; manages unit files for startup/shutdown |
| **UD** | Unsloth Dynamic — a quantisation method by Unsloth that preserves accuracy at low bit-widths |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks like

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:14 AM EST.*
