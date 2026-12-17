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

A future on-demand service is planned:

| Service | Port | Unit | State |
|---|---|---|---|
| vision-model | *(TBD)* | *(TBD)* | on-demand |

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model file stored at `/opt/models/UD-IQ4_XS/` on the node.

### Power & Clock Configuration

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum performance via `jetson_clocks`. A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures clocks are re-locked on every boot after `multi-user.target` is reached.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

| Task | Detail |
|---|---|
| Sudo | Passwordless sudo for `maynard` user |
| Network | Ethernet `eno1` via `nmcli`, DHCP reservation |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA | PATH + LD_LIBRARY_PATH in `/etc/profile.d/cuda.sh` |
| Power | `nvpmodel -m 0` (MAXN) |
| Clocks | `jetson-clocks.service` oneshot unit |
| Docker | Started and enabled |

**2. `tune-agx-architect.yml` — Inference Tuning**

| Task | Detail |
|---|---|
| Power | Re-asserts MAXN + `jetson_clocks` |
| Service | Deploys `llama-server.service` systemd unit |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context | 65,536 tokens |
| User | `maynard` |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `qdrant.service` | standard | Vector database |
| `raphael-rag.service` | standard | RAG retrieval API |
| `llama-server.service` | standard | CUDA inference server |
| `jetson-clocks.service` | oneshot | Lock clocks at boot |

### Drift & Recovery

The node is currently **unreachable** at discovery time (`detected: []` for roles and services). When connectivity is restored, discovery should re-populate detected roles and service states. The `tune-agx-architect.yml` playbook can be re-run idempotently to re-assert the full inference configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC module targeting edge AI and robotics workloads |
| **aarch64** | 64-bit ARM architecture; the instruction set used by the Jetson's CPU |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **GGUF** | A binary file format for storing quantized large language models, used by llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math workloads |
| **LD_LIBRARY_PATH** | Environment variable telling the Linux dynamic linker where to find shared libraries |
| **LLM** | Large Language Model — a neural network trained on text that can generate and reason about language |
| **MAXN** | Maximum Performance power mode on Jetson devices; unlocks all CPU/GPU cores at highest clocks |
| **nvgpu** | NVIDIA's kernel-mode GPU driver for Tegra/SoC platforms |
| **nvpmodel** | NVIDIA command-line tool to set power modes on Jetson devices |
| **PATH** | Environment variable listing directories the shell searches for executable programs |
| **Pi-hole** | Network-level ad blocker that also acts as a DHCP server (used here for IP reservations) |
| **Qdrant** | An open-source vector similarity search engine used for RAG retrieval |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents to an LLM to improve accuracy |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on one package |
| **systemd** | The default init system and service manager on most modern Linux distributions |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit Extra Small) reducing model size while preserving quality |
| **nmcli** | Command-line interface for NetworkManager on Linux |

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:36 AM EST.*
