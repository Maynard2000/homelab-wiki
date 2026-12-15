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

Three services are defined and enabled on the node:

| Service | Port | Systemd Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned on-demand but not yet provisioned.

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a **quantized** (IQ4_XS) variant of the Qwen4-35B-A3B model, split across two GGUF shards and stored at `/opt/models/UD-IQ4_XS/`. The binary lives at `/opt/llama.cpp/build/bin/llama-server`.

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full clock.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures clocks are re-applied on every boot.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via NetworkManager for DHCP reservation through Pi-hole
- CUDA environment variables exported in `/etc/profile.d/cuda.sh`
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Docker service enabled and started

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | enabled at boot |
| `raphael-rag.service` | long-running | enabled at boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

The `llama-server.service` unit is deployed by the `tune-agx-architect.yml` playbook, which binds to `0.0.0.0:8080` with a context size of **65 536 tokens**.

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | Deploy llama-server unit, lock clocks, set model path |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation). The tune playbook runs `nvpmodel -m 0` and `jetson_clocks` idempotently before deploying the systemd unit.

### Network

The node uses interface `eno1` with connection name "Wired connection 1", configured for DHCP with a Pi-hole reservation ensuring a stable IP assignment. SSH access is managed via the standard inventory-defined port.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC for edge AI, based on the Orin architecture with Ampere-generation GPU cores |
| **aarch64** | 64-bit ARM instruction set architecture (also called ARM64) |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an LLM's context to ground responses in factual data |
| **Qdrant** | An open-source vector similarity search engine used to store and query embeddings |
| **GGUF** | A binary file format for storing quantized model weights, used by llama.cpp |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that reduces model size at the cost of minor precision loss |
| **nvpmodel** | NVIDIA's Jetson power-mode management CLI; mode 0 = MAXN (all cores active) |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum frequency for consistent peak performance |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated computation |
| **systemd** | The init system and service manager on Linux; manages unit files for services, timers, and mounts |
| **oneshot** | A systemd service type that runs a single command and exits (used for boot-time tasks) |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically; Pi-hole can reserve fixed IPs per MAC |
| **Drift** | A mismatch between defined intent (what should be running) and detected state (what is actually running) |
| **Tier-2 deep strategist** | The homelab's role designation for the node handling complex, long-context reasoning tasks |
| **Context size** | The maximum number of tokens (word-pieces) the model can consider in a single prompt + response window |

---
*Curated by Raphael from Git + RAG on 2026-12-15 06:21 AM EST.*
