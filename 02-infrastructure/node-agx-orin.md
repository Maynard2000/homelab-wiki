# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/glossary#rag) pipeline** (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

Three systemd-managed services run on `agx-orin`, each bound to a dedicated port:

| Service | Port | Unit | State |
|---|---|---|---|
| Qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** from `/opt/models/UD-IQ4_XS/`. The model is a multi-part GGUF quantized at IQ4_XS precision, split across two shards. The server binds to `0.0.0.0:8080` with a context window of **65 536 tokens**, configured via the `tune-agx-architect.yml` Ansible playbook.

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0 via `nvpmodel`) with clocks locked to maximum via `jetson_clocks`. A dedicated `jetson-clocks.service` systemd unit ensures clock locks persist across reboots. The tuning playbook (`tune-agx-architect.yml`) re-applies both settings before deploying the updated llama-server unit.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Static Ethernet** on `eno1` ("Wired connection 1") configured for Pi-hole DHCP reservation
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (`PATH` and `LD_LIBRARY_PATH`)
- **Baseline packages**: curl, git, htop, tmux, cmake, build-essential, python3-venv
- **Docker** started and enabled
- **apt safe upgrades** applied on first run

---

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit file | Purpose |
|---|---|
| `llama-server.service` | CUDA inference server (Qwen4-35B Architect) |
| `qdrant.service` | Vector database for RAG retrieval |
| `raphael-rag.service` | RAG API layer over Qdrant |
| `jetson-clocks.service` | Oneshot: locks CPU/GPU clocks at boot |

### Ansible Playbooks

| Playbook | Role |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, sudo, CUDA, packages) |
| `tune-agx-architect.yml` | Power tuning + llama-server unit deployment |

Both playbooks target `hosts: agx-orin` with `become: true`. The tuning playbook sets `service_user: maynard`, `llama_bin: /opt/llama.cpp/build/bin/llama-server`, and `model_path` to the two-shard GGUF.

### Connectivity

The node's endpoint is defined in `profile_infra.yaml` with address, SSH port, and FQDN sourced from `inventory.json`. It is currently **not registered** (`registered: false`) and **unreachable** at last discovery — drift is flagged. Once online, it should respond on all three service ports and report detected roles matching its defined intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **ARM64 / aarch64** | A CPU architecture used in mobile/embedded devices and NVIDIA's Jetson line — different from the x86_64 architecture of typical desktops. |
| **CUDA** | NVIDIA's parallel computing platform and API that lets software use the GPU for general-purpose tasks like AI inference. |
| **GGUF** | A file format for storing large language models, optimized for use with llama.cpp. Quantized GGUFs are compressed versions that use less memory. |
| **IQ4_XS** | A specific quantization level (4-bit, extra-small) that reduces model size at the cost of minor precision loss. |
| **nvpmodel** | NVIDIA's command-line tool for setting power modes on Jetson devices (e.g., MAXN = maximum performance). |
| **jetson_clocks** | A Jetson utility that locks CPU, GPU, and memory clocks to their maximum frequencies for consistent peak performance. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before answering, improving factual accuracy. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for RAG pipelines. |
| **llama-server** | The HTTP server component of llama.cpp that serves a GGUF model and exposes an OpenAI-compatible API. |
| **Drift** | A mismatch between the *defined* (intended) state in IaC and the *detected* (actual) state observed on the machine. |
| **IaC** | Infrastructure as Code — managing server configuration through declarative files and automation rather than manual setup. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages how services start, stop, and restart. |
| **nmcli** | Command-line tool for controlling NetworkManager (network connections, DNS, etc.) on Linux.

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:59 PM EST.*
