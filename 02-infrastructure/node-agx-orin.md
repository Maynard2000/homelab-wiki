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

A future **vision-model** service is planned (on-demand, port/unit TBD).

### Inference Model

The `llama-server` service loads the **Qwen4-35B-A3B** model quantized to `UD-IQ4_XS` format. The model file is a two-part GGUF:

- `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

The server binds to `0.0.0.0:8080` with a context window of **65,536 tokens**, making it suitable for long-document reasoning and multi-step architectural planning.

### Power & Clock Configuration

The node runs at maximum performance through two mechanisms:

1. **nvpmodel mode 0 (MAXN)** — sets the Jetson's power envelope to its highest performance state.
2. **jetson_clocks** — locks CPU, GPU, and memory clocks to maximum frequencies, preventing dynamic downclocking.

These are applied both at baseline setup and reinforced in the tuning playbook.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

This playbook performs initial node configuration:

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | Static DHCP reservation via `nmcli` on `eno1` |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot, runs at boot) |
| Docker | Ensures `docker` service is started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook configures `llama-server` specifically for the Architect role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-...gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65536 |

It also re-applies `nvpmodel -m 0` and `jetson_clocks` to ensure clocks remain locked before inference begins.

### systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `jetson-clocks.service` | oneshot | Lock clocks at boot |
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector database |
| `raphael-rag.service` | long-running | RAG API layer |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector store) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Drift & Remediation

The node is currently **unreachable** per discovery scans. When it comes back online, the defined services (qdrant, raphael-rag, llama-server) should all be running. If drift persists, re-run `setup-agx-orin.yml` followed by `tune-agx-architect.yml` to restore the intended state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **AGX Orin** | NVIDIA's high-performance Jetson module targeting edge AI and robotics workloads |
| **aarch64** | 64-bit ARM architecture (also called ARM64) |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU acceleration |
| **GGUF** | A model file format used by llama.cpp for storing quantized LLM weights |
| **nvpmodel** | NVIDIA Jetson utility to switch between predefined power/performance modes |
| **jetson_clocks** | Jetson utility that locks CPU/GPU/memory clocks to maximum frequency |
| **MAXN** | The highest performance power mode (mode 0) on Jetson devices |
| **RAG** | Retrieval-Augmented Generation — combining LLM inference with vector-store lookups |
| **Qdrant** | An open-source vector similarity search engine used as the RAG store |
| **raphael-rag** | Custom API service that orchestrates RAG queries against Qdrant |
| **llama-server** | HTTP server from llama.cpp that serves GGUF models with an OpenAI-compatible API |
| **UD-IQ4_XS** | A quantization scheme (4-bit importance-weighted) reducing model size while preserving quality |
| **Drift** | Mismatch between defined intent (IaC) and detected reality (live state) |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks) |
| **nmcli** | Command-line tool for controlling NetworkManager connections |
| **Tier-1 / Tier-2** | Homelab inference hierarchy:

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:28 PM EST.*
