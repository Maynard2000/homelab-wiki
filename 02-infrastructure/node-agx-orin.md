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

A future **vision-model** service is planned (on-demand, port/unit TBD via inventory variables).

### Loaded Model

The `llama-server` instance runs:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a quantized GGUF model split across two shards, served at **65 536 tokens** context length via the `tune-agx-architect.yml` playbook.

### Baseline Setup (setup-agx-orin.yml)

The Ansible playbook `setup-agx-orin.yml` performs initial provisioning:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** configured as "Wired connection 1" on `eno1` with DHCP (auto) for Pi-hole reservation
- **Package installs:** curl, git, htop, tmux, cmake, build-essential, python3-venv
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (PATH + LD_LIBRARY_PATH)
- **Power mode** set to MAXN (`nvpmodel -m 0`)
- **Clock locking** via a oneshot systemd unit (`jetson-clocks.service`) that runs `jetson_clocks` at boot
- **Docker** started and enabled

### Architect Tuning (tune-agx-architect.yml)

The `tune-agx-architect.yml` playbook reconfigures `llama-server` specifically for the Architect role:

- Ensures MAXN power mode and locked clocks at runtime
- Deploys a systemd unit binding to `0.0.0.0:8080`
- Sets context size to **65 536** tokens
- Model path: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- Binary: `/opt/llama.cpp/build/bin/llama-server`
- Service user: `maynard`

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (multi-user.target) |
| `llama-server.service` | long-running | Boot (after network) |
| `qdrant.service` | long-running | Boot |
| `raphael-rag.service` | long-running | Boot |

### Ansible Playbooks

| Playbook | Repo | Purpose |
|---|---|---|
| `setup-agx-orin.yml` | lab-runner | Baseline provisioning |
| `tune-agx-architect.yml` | lab-runner | LLM role tuning |

### Connectivity Notes

- SSH access via standard port (defined in inventory as `${INVENTORY.agx-orin.ssh_port}`)
- Ethernet interface `eno1` uses DHCP; static IP assigned via Pi-hole DHCP reservation
- The node is currently **unreachable** at discovery time (`registered: false`, `drift: present`), meaning live detection cannot confirm running state — defined configuration is the source of truth

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all core computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents into an LLM prompt to ground responses in real data |
| **GGUF** | GPT-Generated Unified Format — file format for storing quantized LLM weights used by llama.cpp |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **DHCP** | Dynamic Host Configuration Protocol — network protocol that automatically assigns IP addresses to devices |
| **LLM** | Large Language Model — AI model trained on massive text corpora to generate and reason about language |
| **API** | Application Programming Interface — a defined way for software components to communicate over a network |
| **Drift** | Discrepancy between defined (intended) configuration and detected (actual) state on a node |
| **MAXN** | Maximum Power mode on Jetson — unlocks all CPU/GPU cores at highest clock speeds |
| **oneshot** | A systemd service type that runs once to completion (e.g., a boot-time setup task) |
| **aarch64** | 64-bit ARM architecture — the instruction set used by the Jetson AGX Orin |
| **Vector DB** | Database optimized for storing and searching high-dimensional embeddings (numerical representations of text) |
| **Context size** | Maximum number of tokens (word fragments) an LLM can consider at once during inference |
| **Quantized** | Model weights compressed to lower precision (e.g

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:25 PM EST.*
