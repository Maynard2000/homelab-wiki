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

A future **vision-model** service is planned (on-demand, port/unit TBD via inventory variables).

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35B-parameter Mixture-of-Experts model (Qwen4-35B-A3B) quantised to IQ4_XS format, split across two GGUF shards. The model path on disk is `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.

### Power & Clock Configuration

The node runs at **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures clocks are locked on every boot after `multi-user.target`.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS configuration |
| `tune-agx-architect.yml` | LLM inference tuning |

#### `setup-agx-orin.yml` — Baseline Configuration

This playbook performs initial provisioning:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
- **Ethernet** (`eno1`, "Wired connection 1") configured for DHCP with a Pi-hole reservation — no static IP on the node itself.
- **Package installs:** `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
- **CUDA environment:** `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
- **Power mode:** `nvpmodel -m 0` applied immediately.
- **Clock lock service:** `jetson-clocks.service` created and enabled.
- **Docker:** started and enabled.

#### `tune-agx-architect.yml` — Inference Tuning

This playbook configures `llama-server` for the Architect role:

- **Power:** re-applies `nvpmodel -m 0` and `jetson_clocks` (idempotent).
- **Systemd unit** deployed to `/etc/systemd/system/llama-server.service` with these key parameters:

| Variable | Value |
|---|---|
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |
| `service_user` | `maynard` |

The server binds to all interfaces on port 8080, making it reachable from other homelab nodes for inference requests.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Drift & Reachability

The node is currently **unreachable** at discovery time (`detected: unreachable`). All three services show as `defined` but have no live `detected` state. The RAG knowledge hits confirm that when online, all three services run and the Qwen4-35B model loads successfully. The defined intent in `profile_infra.yaml` is authoritative until connectivity is restored.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the instruction set the Jetson uses |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated computation |
| **Docker** | Container runtime that packages applications into isolated, portable containers |
| **Drift** | Mismatch between defined intent (what should be running) and detected state (what is actually running) |
| **GGUF** | File format for llama.cpp models; stores quantised weights and metadata |
| **IQ4_XS** | A quantisation scheme reducing model weights to ~4-bit for memory efficiency |
| **LLM** | Large Language Model — a neural network trained on text for generation/reasoning |
| **MAXN** | Maximum Performance power mode on Jetson devices (mode 0 in `nvpmodel`) |
| **MoE** | Mixture of Experts — architecture where only a subset of parameters activate per token |
| **nvgpu** | NVIDIA GPU kernel driver; the accelerator interface on Jetson SoCs |

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:23 PM EST.*
