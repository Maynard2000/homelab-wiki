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

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### Inference Model

The `llama-server` service loads the model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port **8080**. This is a 35-billion-parameter Mixture-of-Experts model quantised to IQ4_XS format, split across two GGUF shards. The tuning playbook (`tune-agx-architect.yml`) configures it with:

- **Context size:** 65,536 tokens
- **Bind address:** `0.0.0.0:8080`
- **Binary path:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Service user:** `maynard`

### Power & Performance

The node runs at **MAXN power mode** (mode 0) with **locked clocks** via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that locks clocks after `multi-user.target`.
2. **Playbook enforcement** — `tune-agx-architect.yml` runs `nvpmodel -m 0` and `jetson_clocks` before deploying the inference unit.

### CUDA Environment

CUDA paths are configured globally via `/etc/profile.d/cuda.sh`, exporting `/usr/local/cuda/bin` to `PATH` and `/usr/local/cuda/lib64` to `LD_LIBRARY_PATH`.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, power |
| `tune-agx-architect.yml` | Inference tuning, systemd unit |

**`setup-agx-orin.yml`** performs initial provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up `Wired connection 1` on interface `eno1` via DHCP (for Pi-hole reservation)
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Applies CUDA environment profile
- Sets MAXN power mode and creates `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** deploys the inference stack:

- Enforces MAXN power mode and locked clocks
- Writes the `llama-server.service` systemd unit with CUDA inference configuration for the Qwen4-35B Architect role

### systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | `multi-user.target` |
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | *(system default)* |
| `raphael-rag.service` | long-running | *(system default)* |

### Network & Ports

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant vector DB | HTTP/gRPC |
| 8002 | raphael-rag API | HTTP |
| 8080 | llama-server (LLM) | HTTP |

The node connects via Ethernet (`eno1`) with DHCP. SSH access uses the standard port defined in inventory. The node is currently **unregistered** (`registered: false`) in `profile_infra.yaml`, meaning it is not yet fully integrated into automated discovery.

### Drift & Remediation

Current drift: **present**. The node is unreachable at discovery time, so all detected roles and services are empty. Once connectivity is restored, discovery should confirm the three defined services and the Qwen4-35B model load. The defined state in `profile_infra.yaml` is authoritative — no manual intervention is needed beyond restoring network access.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all core computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimised for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents to an LLM before generating answers |
| **LLM** | Large Language Model — AI model trained on vast text to generate and reason about language |
| **MoE** | Mixture of Experts — model architecture using multiple sub-networks, activating only relevant ones per token |
| **GGUF** | GPT-Generated Unified Format — file format for storing quantised LLM weights used by llama.cpp |
| **IQ4_XS** | A quantisation scheme compressing model weights to ~4-bit for reduced memory use |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform for GPU-accelerated general-purpose computing |
| **MAXN** | Maximum Performance power mode on Jetson — unlocks all CPU/GPU cores at highest clocks |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to network devices |
| **Pi-hole** | Network-level

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:02 AM EST.*
