# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

---

## Configuration & Components

### Services

Three services are defined and enabled on the node:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned with state `on-demand` (port and unit TBD via inventory variables).

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a quantized GGUF model split across two shards, stored at `/opt/models/UD-IQ4_XS/`.

### Network Configuration

The node uses a wired Ethernet connection (`eno1`) managed by NetworkManager under the connection profile **"Wired connection 1"**. DHCP is used (`method4: auto`) with a Pi-hole DHCP reservation ensuring a stable IP assignment.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS configuration |
| `tune-agx-architect.yml` | Inference tuning & model serving |

#### Baseline Setup (`setup-agx-orin.yml`)

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Ethernet** configured for DHCP with Pi-hole reservation
3. **System packages** installed: curl, git, htop, tmux, cmake, build-essential, python3-venv
4. **CUDA environment** exported via `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH and lib64 to LD_LIBRARY_PATH)
5. **Power mode** set to MAXN (`nvpmodel -m 0`)
6. **Clock locking** via a oneshot systemd unit `jetson-clocks.service` that runs `/usr/bin/jetson_clocks` at boot
7. **Docker** started and enabled

#### Architect Tuning (`tune-agx-architect.yml`)

1. **Power & clocks** re-asserted (`nvpmodel -m 0` + `jetson_clocks`)
2. **llama-server systemd unit** deployed to `/etc/systemd/system/llama-server.service` with:
   - Binary: `/opt/llama.cpp/build/bin/llama-server`
   - Model: `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
   - Bind: `0.0.0.0:8080`
   - Context size: **65,536 tokens**
   - Service user: `maynard`

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (multi-user.target) |
| `llama-server.service` | long-running | Boot (after network) |
| `qdrant.service` | long-running | Boot |
| `raphael-rag.service` | long-running | Boot |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **GGUF** | A binary file format for storing quantized large language models, used by llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized electronic circuit designed for parallel math, repurposed for AI inference |
| **IQ4_XS** | A quantization scheme (importance-aware 4-bit extra-small) that compresses model weights to reduce memory usage |
| **LD_LIBRARY_PATH** | Environment variable telling the Linux dynamic linker where to find shared libraries |
| **LLM** | Large Language Model — a neural network trained on text that can generate and reason about language |
| **MAXN** | Maximum Power mode on Jetson devices — unlocks all CPU/GPU cores at highest clock speeds |
| **nvpmodel** | NVIDIA's command-line tool for selecting power/performance modes on Jetson hardware |
| **PATH** | Environment variable listing directories the shell searches for executable programs |
| **Pi-hole** | A network-level ad blocker that also acts as a DNS server and DHCP manager |
| **Qdrant** | An open-source vector similarity search engine used for RAG retrieval |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents to an LLM to improve factual accuracy |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single die |
| **systemd** | The default init system and service manager on most modern Linux distributions |
| **UD** | Unsloth Dynamic — a quantization method by Unsloth that preserves accuracy at lower bit-widths |
| **nvgpu** | NVIDIA's kernel-mode GPU driver for Tegra/Jetson platforms |
| **oneshot** | A systemd service type that runs a single command and exits (used for boot-time tasks) |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:03 PM EST.*
