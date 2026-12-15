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

A future **vision-model** service is planned on-demand but not yet provisioned.

### Loaded Model

The node runs **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** on port 8080 via llama.cpp. This is a quantized GGUF model split across two shards, served with a **65 536-token context window** — the largest context in the homelab, enabling deep multi-step reasoning.

### Power & Clock Configuration

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at maximum frequency).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking during inference.

A dedicated `jetson-clocks.service` systemd unit ensures these clocks are re-applied on every boot via a `oneshot` service triggered after `multi-user.target`.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via NetworkManager for DHCP reservation through Pi-hole
- CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) set in `/etc/profile.d/cuda.sh`
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Docker service enabled and started

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB API) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (OpenAI-compat API) |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `After=network.target` |
| `qdrant.service` | long-running | enabled at boot |
| `raphael-rag.service` | long-running | enabled at boot |
| `jetson-clocks.service` | oneshot | `After=multi-user.target` |

The `llama-server.service` unit is deployed by `tune-agx-architect.yml` and binds to `0.0.0.0:8080`, running as user `maynard` with the binary at `/opt/llama.cpp/build/bin/llama-server` and model at `/opt/models/UD-IQ4_XS/`.

### Ansible Playbooks

| Playbook | Repo | Purpose |
|---|---|---|
| `setup-agx-orin.yml` | lab-runner | Baseline OS + CUDA + Docker |
| `tune-agx-architect.yml` | lab-runner | Power mode, clocks, llama-server unit |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation).

### Drift & Reachability

The node is currently **unreachable** at discovery time (`registered: false`, `detected: unreachable`). All three services show as `enabled` in defined state but return empty detected arrays. The loaded model record (`:8080 -> Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`) persists from the last successful discovery snapshot. When the node comes back online, a discovery refresh should reconcile detected state against defined intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance Jetson embedded modules |
| **ARM64 / aarch64** | A 64-bit processor architecture designed by ARM, used in mobile devices and embedded systems — contrasted with x86_64 used in desktops/servers |
| **CUDA** | NVIDIA's parallel computing platform and API that lets software use the GPU for general-purpose processing |
| **Docker** | A platform for running applications in lightweight, isolated containers |
| **GGUF** | A file format for storing large language models, optimized for use with llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math, repurposed for AI inference |
| **IQ4_XS** | A specific quantization scheme (4-bit with extra-small blocks) that compresses model weights to reduce memory usage |
| **Jetson** | NVIDIA's family of embedded AI computers for edge computing |
| **llama.cpp** | An open-source C++ framework for running LLMs locally with efficient CPU/GPU inference |
| **MAXN** | Maximum Performance power mode on Jetson devices — all cores run at full clock speed |
| **nvgmodel** | NVIDIA's command-line tool for setting power modes on Jetson hardware |
| **nvgpu** | The NVIDIA GPU driver/kernel module on Jetson platforms |
| **Pi-hole** | A network-level ad blocker that also acts as a DHCP server |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines |

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:19 AM EST.*
