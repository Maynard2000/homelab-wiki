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

| Service | Port | Systemd Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned (on-demand, port TBD).

### Loaded Model

The `llama-server` instance runs **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter Mixture-of-Experts model quantised to IQ4_XS format, split across two GGUF shards. It serves at 65 536-token context length, bound to `0.0.0.0:8080`.

### Power & Clock Configuration

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated `jetson-clocks.service` ensures clock locking persists across reboots.

### Key Paths

| Item | Path |
|---|---|
| llama-server binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model file | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` |
| CUDA profile | `/etc/profile.d/cuda.sh` |

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

- Configures passwordless sudo for user `maynard`
- Sets up `Wired connection 1` (interface `eno1`) via `nmcli` for DHCP reservation with Pi-hole
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA `PATH` and `LD_LIBRARY_PATH` in `/etc/profile.d/cuda.sh`
- Sets power mode to MAXN and creates `jetson-clocks.service` for boot-time clock locking
- Ensures Docker is started and enabled

**2. `tune-agx-architect.yml` — Architect Role Tuning**

- Re-applies MAXN power mode and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit configured for the Architect role:
  - Binary: `/opt/llama.cpp/build/bin/llama-server`
  - Model: Qwen4-35B-A3B (IQ4_XS, shard 1 of 2)
  - Bind: `0.0.0.0:8080`
  - Context size: `65536`
  - Service user: `maynard`

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Network

The node uses interface `eno1` with DHCP (managed by Pi-hole reservations). SSH access is configured via the inventory-defined `ssh_port`. The node is **not yet registered** in the IaC inventory (`registered: false`), meaning discovery cannot reach it — hence the drift flag.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimised for AI/math workloads |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents into an LLM prompt to ground answers in real data |
| **LLM** | Large Language Model — AI model trained on vast text to generate/understand language |
| **MoE** | Mixture of Experts — model architecture using multiple sub-networks ("experts"), activating only a subset per token for efficiency |
| **GGUF** | GPT-Generated Unified Format — file format for storing quantised LLM weights used by llama.cpp |
| **IQ4_XS** | A specific quantisation scheme (4-bit, extra-small) reducing model size with minimal quality loss |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU programming |
| **systemd** | Init system and service manager for Linux — handles boot, service lifecycle, and dependencies |
| **Docker** | Container platform — packages apps with dependencies into isolated, portable containers |
| **Ansible** | Automation tool that configures machines via declarative YAML "playbooks" over SSH |
| **nmcli** | Network Manager command-line interface — controls network connections on Linux |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **Pi-hole** | Network-level ad blocker that also acts as a DNS server and DHCP manager |
| **Drift** | Mismatch between defined intent (what should be) and detected state (what is) |
| **MAXN** | Maximum Performance power mode on Jetson — unlocks all CPU/GPU cores at highest clocks |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory frequencies to maximum for consistent performance |
| **aarch64** | 64-bit ARM architecture — the

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:40 AM EST.*
