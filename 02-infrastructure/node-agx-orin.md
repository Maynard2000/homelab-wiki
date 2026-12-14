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

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### Loaded Model

The `llama-server` instance runs **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter Mixture-of-Experts model quantised to IQ4_XS format, split across two GGUF shards. Context window is set to **65 536 tokens**, enabling deep multi-step reasoning.

### Power & Clock Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at highest frequency).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking during inference.

These are applied both at runtime (via the tune playbook) and persistently at boot (via a dedicated `jetson-clocks.service`).

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from a fresh state:

1. Passwordless sudo for user `maynard`
2. Ethernet (`eno1`) configured via NetworkManager for DHCP reservation through Pi-hole
3. System packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
4. CUDA environment variables exported via `/etc/profile.d/cuda.sh`
5. Power mode set to MAXN and clock-locking service enabled
6. Docker started and enabled

---

## Deployment & Wiring

### Systemd Units

| Unit | Trigger | Function |
|---|---|---|
| `jetson-clocks.service` | Boot (oneshot) | Locks clocks to max |
| `llama-server.service` | Boot | Inference API on :8080 |
| `qdrant.service` | Boot | Vector store on :6333 |
| `raphael-rag.service` | Boot | RAG API on :8002 |

The `llama-server.service` unit (deployed by `tune-agx-architect.yml`) binds to `0.0.0.0:8080`, runs as user `maynard`, and points to the model at `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` with `--ctx-size 65536`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP (REST) |
| 8002 | raphael-rag | HTTP (API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Ansible Playbooks

| Playbook | Repo | Purpose |
|---|---|---|
| `setup-agx-orin.yml` | lab-runner | Baseline provisioning |
| `tune-agx-architect.yml` | lab-runner | Power/clock + llama-server unit |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation). The tune playbook deploys the systemd unit file to `/etc/systemd/system/llama-server.service` and applies power settings idempotently.

### Network Identity

The node's IP, SSH port, and FQDN are resolved from `inventory.json` at runtime. Ethernet interface `eno1` is configured for DHCP with a Pi-hole reservation, ensuring a stable address for Ansible targeting and service discovery.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated into a single chip |
| **GPU** | Graphics Processing Unit — parallel processor optimised for math-heavy workloads |
| **nvgpu** | NVIDIA GPU kernel driver module on Jetson platforms |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents into an LLM prompt to ground answers |
| **LLM** | Large Language Model — neural network trained on text to generate and reason about language |
| **MoE** | Mixture of Experts — model architecture that activates only a subset of parameters per token, reducing compute |
| **GGUF** | GPT-Generated Unified Format — file format for storing quantised LLM weights used by llama.cpp |
| **IQ4_XS** | A specific quantisation scheme (importance-weighted 4-bit extra-small) that compresses model weights with minimal quality loss |
| **MAXN** | Maximum Performance power mode on Jetson — enables all CPU/GPU cores at peak frequency |
| **nvpmodel** | NVIDIA power-model CLI tool for selecting Jetson power profiles |
| **jetson_clocks** | NVIDIA utility that locks hardware clocks to maximum, disabling dynamic frequency scaling |
| **systemd** | Init system and service manager on Linux — handles boot, service lifecycle, and dependencies |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks) |
| **Docker**

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:32 PM EST.*
