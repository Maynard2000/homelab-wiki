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

A future **vision-model** service is planned (on-demand, port TBD).

### Loaded Model

The `llama-server` instance runs:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter Qwen4 model in IQ4_XS quantisation, split across two GGUF shards. It is served at **65 536 tokens** of context, bound to `0.0.0.0:8080`.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at maximum frequency).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking during inference.

These are applied both at boot (via a dedicated systemd oneshot unit) and re-applied by the tuning playbook whenever the Architect role is (re)configured.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via NetworkManager for Pi-hole DHCP reservation
- CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) set in `/etc/profile.d/cuda.sh`
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Docker service enabled and started
- `jetson-clocks.service` created and enabled for persistent clock locking

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector ops) |
| 8002 | raphael-rag | HTTP (API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | enabled at boot |
| `raphael-rag.service` | long-running | enabled at boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

The `llama-server.service` unit is deployed by `tune-agx-architect.yml` and points to the binary at `/opt/llama.cpp/build/bin/llama-server` with the model path `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.

### Ansible Playbooks

| Playbook | Role |
|---|---|
| `setup-agx-orin.yml` | Baseline OS provisioning |
| `tune-agx-architect.yml` | Power tuning + llama-server deploy |

Both target `hosts: agx-orin` with `become: true`. The tuning playbook sets `service_user: maynard` and binds inference to all interfaces on port 8080.

### Connectivity Note

The node is currently **unreachable** at discovery time (`registered: false`, `status.detected: unreachable`). When it comes back online, a discovery run should populate the `detected` roles and services fields, clearing drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimised for AI/math workloads |
| **nvgpu** | NVIDIA GPU kernel driver module on Jetson platforms |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents into an LLM prompt for grounded answers |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for quantised LLMs |
| **IQ4_XS** | A quantisation scheme compressing model weights to ~4-bit for reduced memory use |
| **LLM** | Large Language Model — a neural network trained on text, capable of generation and reasoning |
| **API** | Application Programming Interface — a software interface allowing programs to communicate |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **oneshot** | A systemd unit type that runs a single command then exits (used for boot-time tasks) |
| **nvpmodel** | NVIDIA power-model CLI tool for selecting Jetson power/clock profiles |
| **jetson_clocks** | NVIDIA utility that locks all clocks to maximum for sustained performance |
| **MAXN** | Maximum Performance power mode on Jetson (mode 0) — all cores at full speed |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically on a network |
| **Pi-hole** | Network-level ad blocker that also acts as a DHCP server |
| **NetworkManager** | Linux daemon for managing network connections (`nmcli` is its CLI) |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:24 AM EST.*
