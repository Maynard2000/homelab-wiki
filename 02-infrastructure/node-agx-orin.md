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

The `llama-server` service loads model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080. This is a quantized GGUF model served via llama.cpp compiled with CUDA support for the Orin GPU.

### Power & Clock Configuration

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated `jetson-clocks.service` ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA env, power mode |
| `tune-agx-architect.yml` | Deploy llama-server unit for Architect role |

### Baseline Setup (`setup-agx-orin.yml`)

The baseline playbook performs:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Network config** — Ethernet interface `eno1` set to DHCP via NetworkManager (`Wired connection 1`), reserved through Pi-hole
3. **Package install** — curl, git, htop, tmux, cmake, build-essential, python3-venv
4. **CUDA environment** — `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
5. **Power mode** — `nvpmodel -m 0` (MAXN)
6. **Clock lock service** — `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`)
7. **Docker** — started and enabled

### Architect Tuning (`tune-agx-architect.yml`)

This playbook deploys the inference-specific configuration:

- **Power:** Re-applies `nvpmodel -m 0` and `jetson_clocks`
- **llama-server unit** deployed to `/etc/systemd/system/llama-server.service`
- **Key variables:**

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (API) |
| 8080 | llama-server | HTTP (inference) |

### Connectivity Notes

The node is currently **unreachable** at discovery time (`drift: present`). When online, it binds all services to `0.0.0.0`, making them accessible on the local network. SSH access uses the standard port configured in inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson modules (Automated GPU eXperience) |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to network devices |
| **GGUF** | A binary file format for storing llama.cpp models, optimized for efficient inference |
| **GPU** | Graphics Processing Unit — a specialized processor for parallel workloads like AI inference |
| **IQ4_XS** | A quantization scheme (4-bit extra-small) that reduces model size with minimal quality loss |
| **LD_LIBRARY_PATH** | Environment variable telling the dynamic linker where to find shared libraries |
| **MAXN** | Maximum Performance mode on Jetson — unlocks all CPU/GPU cores at highest clocks |
| **nvpmodel** | NVIDIA's command-line tool to set power/thermal profiles on Jetson devices |
| **Pi-hole** | Network-level ad blocker that also serves as a DHCP server with static reservations |
| **Qdrant** | An open-source vector similarity search engine used for RAG retrieval |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents to an LLM to improve accuracy |
| **SoC** | System on a Chip — all computing components integrated onto a single circuit |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **UD** | Unsloth Dynamic — a fine-tuning/quantization method by Unsloth AI |
| **x86_64** | The 64-bit instruction set architecture used by Intel/AMD desktop CPUs |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:51 PM EST.*
