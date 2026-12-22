# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves the homelab as the **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag [API](/glossary#api) — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: none` — all defined services are detected as running and match intent.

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
| Detected (live) | tier-2-deep-strategist, edge-ai-worker |
| Future (planned) | vision-inference, ml-offload |

---

## Configuration & Components

### Services

Three systemd-managed services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | LLM inference (Qwen4-35B) |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API backend |
| qdrant | 6333 | `qdrant.service` | Vector database |

The loaded model is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080.

### llama-server Configuration

The `tune-agx-architect.yml` playbook deploys the systemd unit with these key parameters:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080` (all interfaces)
- **[Context size](/glossary#context-size):** 65,536 tokens
- **Service user:** `maynard`

The playbook also locks the Jetson to maximum performance via `nvpmodel -m 0` (MAXN power mode) and `jetson_clocks` before deploying the unit.

### Baseline Setup (setup-agx-orin.yml)

The provisioning playbook configures:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) set to DHCP via NetworkManager (`Wired connection 1`) for Pi-hole reservation
- CUDA environment variables in `/etc/profile.d/cuda.sh`
- `nvpmodel -m 0` for MAXN power mode
- A `jetson-clocks.service` oneshot unit to lock CPU/GPU clocks at boot
- [Docker](/glossary#docker) started and enabled
- Baseline packages: curl, git, htop, tmux, cmake, build-essential, python3-venv

---

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (API) |
| 8080 | llama-server | HTTP (inference) |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | enabled at boot |
| `raphael-rag.service` | long-running | enabled at boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, CUDA, power, Docker) |
| `tune-agx-architect.yml` | Deploy llama-server unit with Architect role config |

Both playbooks target `hosts: agx-orin` with `become: true`. The tune playbook is idempotent — it copies the systemd unit file and applies power/clock settings on every run.

### Network

The node uses DHCP on interface `eno1` with a Pi-hole DHCP reservation for a stable IP. SSH access is configured via the standard inventory `ssh_port` variable.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC/module for edge AI and robotics workloads |
| **aarch64** | 64-bit ARM architecture; the CPU instruction set on the Jetson |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically on a network |
| **GGUF** | A file format for storing quantized large language models used by llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math |
| **MAXN** | Maximum Performance power mode on Jetson devices (`nvpmodel -m 0`) |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface |
| **Pi-hole** | A network-level ad blocker that also acts as a DNS server and DHCP manager |
| **Qdrant** | An open-source vector similarity search engine used for RAG retrieval |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents into an LLM prompt to improve accuracy |
| **SoC** | System on a Chip — all major computing components integrated onto a single circuit |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **UD-IQ4_XS** | An ultra-dense 4-bit quantization scheme that reduces model size while preserving quality |
| **nvpmodel** | NVIDIA command-line tool to switch power modes on Jetson devices |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/EMC clocks to their maximum frequency |
| **Drift** | A mismatch between defined (intent) and detected (reality) state in IaC |
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled files |

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:01 AM EST.*
