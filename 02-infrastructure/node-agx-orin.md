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
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API backend |
| qdrant | 6333 | `qdrant.service` | Vector database |

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a **quantized** (IQ4_XS) variant of the Qwen4-35B-A3B model, split across two GGUF shards. The model path on disk is `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **nvpmodel -m 0** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at max frequency).
- **jetson_clocks** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, eliminating dynamic frequency scaling.

These are applied both at runtime (via the tune playbook) and at boot (via a dedicated `jetson-clocks.service` oneshot unit).

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

1. Passwordless sudo for user `maynard`
2. Ethernet (`eno1`) configured via NetworkManager for DHCP reservation
3. System packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
4. CUDA environment variables exported in `/etc/profile.d/cuda.sh`
5. MAXN power mode set and `jetson-clocks.service` created
6. Docker service enabled

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server | HTTP (OpenAI-compat) |
| 8002 | raphael-rag | HTTP (API) |
| 6333 | qdrant | HTTP (vector DB) |

The `llama-server` binds to `0.0.0.0:8080`, making it reachable from other homelab nodes.

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | system boot |
| `raphael-rag.service` | long-running | system boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

The `llama-server.service` unit is deployed by the `tune-agx-architect.yml` playbook with the following key parameters:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Context size:** 65 536 tokens
- **Bind:** `0.0.0.0:8080`
- **Service user:** `maynard`

### Ansible Playbooks

| Playbook | Repo | Purpose |
|---|---|---|
| `setup-agx-orin.yml` | lab-runner | Baseline provisioning |
| `tune-agx-architect.yml` | lab-runner | Power + llama-server config |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation).

### Connectivity

The node is registered in `profile_infra.yaml` with `registered: false` and its endpoint details are templated from inventory (`${INVENTORY.agx-orin.ip}`, `${INVENTORY.agx-orin.ssh_port}`). SSH access uses the `maynard` user with passwordless sudo.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all computing components (CPU, GPU, memory controller) integrated into a single chip. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before generating a response, improving factual accuracy. |
| **GGUF** | A file format for storing quantized LLM weights, designed for use with llama.cpp. |
| **IQ4_XS** | A specific quantization scheme (4-bit, extra-small) that reduces model size at the cost of minor quality loss. |
| **nvpmodel** | NVIDIA's command-line tool for setting power modes on Jetson devices (mode 0 = MAXN, maximum performance). |
| **jetson_clocks** | A Jetson utility that locks CPU/GPU/memory clocks to maximum frequency, preventing thermal throttling or dynamic downclocking. |
| **MAXN** | The highest power mode on Jetson AGX Orin — all CPU and GPU cores run at maximum clock speed. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **nvgpu** | The kernel-level GPU driver module on NVIDIA Tegra/Jetson platforms. |
| **a

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:59 PM EST.*
