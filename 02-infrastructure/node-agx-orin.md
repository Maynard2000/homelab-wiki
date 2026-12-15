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

Three systemd-managed services are defined and enabled on `agx-orin`:

| Service | Port | Unit File | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned (on-demand state) but not yet provisioned.

### Loaded Model

The `llama-server` instance runs:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter Mixture-of-Experts model (Qwen4-35B-A3B) quantised to IQ4_XS format, split across two GGUF shards. The model is served at 65 536-token context length, bound to `0.0.0.0:8080`.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **nvpmodel -m 0** — sets MAXN power mode (all CPU/GPU cores active at max frequency)
- **jetson_clocks** — locks CPU, GPU, and memory clocks to their maximum supported frequencies

A dedicated `jetson-clocks.service` ensures clock locking persists across reboots (oneshot unit, `RemainAfterExit=yes`, triggered at `multi-user.target`).

### User & Access

The service user is `maynard`, configured with passwordless sudo via `/etc/sudoers.d/maynard`. The llama.cpp binary lives at `/opt/llama.cpp/build/bin/llama-server` and models are stored under `/opt/models/UD-IQ4_XS/`.

---

## Deployment & Wiring

### Network Configuration

The node uses interface `eno1` with NetworkManager connection profile **"Wired connection 1"**, configured for DHCP (method4: auto). A Pi-hole DHCP reservation ensures a stable IP assignment. The baseline playbook reloads the connection after any change.

### Ansible Playbooks

| Playbook | Role |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA paths, power mode |
| `tune-agx-architect.yml` | Deploy llama-server unit, lock clocks, set model params |

**`setup-agx-orin.yml`** performs:

1. Passwordless sudo for `maynard`
2. Ethernet DHCP configuration via `nmcli`
3. `apt` cache refresh + safe upgrades
4. Baseline packages: curl, git, htop, tmux, cmake, build-essential, python3-venv
5. CUDA environment via `/etc/profile.d/cuda.sh` (PATH + LD_LIBRARY_PATH)
6. MAXN power mode + `jetson-clocks.service`
7. Docker service enabled and started

**`tune-agx-architect.yml`** performs:

1. Lock clocks (`nvpmodel -m 0` + `jetson_clocks`)
2. Deploy the `llama-server.service` systemd unit with full CUDA inference parameters (bind `0.0.0.0:8080`, context 65536, model path to Qwen4-35B GGUF)

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP/gRPC |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Drift & Reconciliation

Current state: `drift: present`. The node is unreachable during discovery, so detected services and roles are empty. Once the node comes back online, a discovery run should confirm all three services are running and the Qwen4 model is loaded. The RAG knowledge hits (from a prior successful discovery) show all three services in `running` state with the correct model — this represents the expected steady-state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules (Advanced GPU eXperience) |
| **SoC** | System on a Chip — all computing components integrated onto a single circuit |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **nvgpu** | NVIDIA GPU kernel driver module on Tegra/ARM platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents into an LLM prompt to ground responses in factual data |
| **GGUF** | GPT-Generated Unified Format — the standard file format for llama.cpp models, supporting quantisation and metadata |
| **IQ4_XS** | A specific quantisation scheme (importance-matrix quantisation, 4-bit extra-small) that reduces model size while preserving quality |
| **MoE** | Mixture of Experts — an architecture where only a subset of model parameters ("experts") are activated per token, enabling large total parameter counts with lower compute cost |
| **MAXN** | Maximum Power mode on Jetson — unlocks all CPU/GPU cores at peak frequency |
| **nvpmodel** | NVIDIA power-model CLI tool for switching between Jetson power profiles |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum for consistent performance |
| **nmcli** | NetworkManager command-line interface for managing network connections on Linux |
| **systemd** | The default init system and service manager on modern Linux distributions |
| **oneshot** | A systemd service type for tasks that run

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:35 AM EST.*
