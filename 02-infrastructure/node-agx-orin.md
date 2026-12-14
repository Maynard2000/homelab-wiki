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

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand state) but not yet provisioned.

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

Model path on disk: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **nvpmodel -m 0** — sets MAXN power mode (all CPU/GPU cores active)
- **jetson_clocks** — locks CPU, GPU, and memory clocks to maximum frequency

These are applied both at boot (via a dedicated systemd oneshot unit) and re-applied during tuning playbook runs.

### Baseline Setup (setup-agx-orin.yml)

The provisioning playbook configures:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) set to DHCP via NetworkManager ("Wired connection 1") for Pi-hole reservation
- CUDA environment variables in `/etc/profile.d/cuda.sh`
- Baseline packages: curl, git, htop, tmux, cmake, build-essential, python3-venv
- Docker service enabled and started
- `jetson-clocks.service` created and enabled for persistent clock locking

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit | Purpose |
|---|---|
| `llama-server.service` | CUDA inference server (Qwen4-35B Architect) |
| `qdrant.service` | Vector similarity search engine |
| `raphael-rag.service` | RAG API layer over Qdrant |
| `jetson-clocks.service` | Oneshot — locks clocks at boot |

The `llama-server.service` unit is deployed by `tune-agx-architect.yml` with these key parameters:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Bind:** `0.0.0.0:8080`
- **Context size:** 65 536 tokens
- **Service user:** `maynard`
- **After:** `network.target`

### Ansible Playbooks

| Playbook | Role |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | Deploy llama-server unit, lock clocks |

### Connectivity

The node connects via Ethernet on interface `eno1` with DHCP (Pi-hole reservation). SSH access uses the `maynard` user with passwordless sudo. The node is currently **unreachable** at discovery time (`registered: false`, `detected: unreachable`), meaning it may be powered off or offline on the network.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single chip |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents to an LLM before answering |
| **LLM** | Large Language Model — AI model trained on massive text to generate/understand language |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform for GPU-accelerated computing |
| **systemd** | Linux init system and service manager |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks) |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses |
| **Pi-hole** | Network-level ad blocker that also acts as a DHCP server |
| **MAXN** | Maximum power mode on Jetson — unlocks all CPU/GPU cores at full clock |
| **nvpmodel** | NVIDIA power-model CLI tool to switch Jetson power modes |
| **jetson_clocks** | NVIDIA CLI tool that locks CPU/GPU/memory clocks to maximum |
| **GGUF** | File format for llama.cpp models (quantized weights + metadata) |
| **IQ4_XS** | A quantization scheme — 4-bit extra-small, reducing model size at some quality cost |
| **Qdrant** | Open-source vector database for similarity search |
| **Docker** | Container platform for packaging and running applications in isolated environments |
| **Ansible** | Automation tool that configures machines via YAML playbooks over SSH |
| **Drift** | Mismatch between defined intent and detected reality on a node |
| **Context size** | Maximum number of tokens (words/subwords) the model can consider at once |
| **Tier-1 / Tier-2** | Homelab's inference hierarchy — tier-1 for fast small-model tasks,

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:59 AM EST.*
