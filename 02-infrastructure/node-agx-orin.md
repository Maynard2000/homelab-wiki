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

### Inference Model

The `llama-server` service loads the model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080. This is a multi-part GGUF model file (2 shards) stored at `/opt/models/UD-IQ4_XS/`. The model is quantized using the **UD-IQ4_XS** scheme, balancing quality and memory footprint for the Jetson's unified memory architecture.

### Power & Performance Tuning

The node is configured for maximum performance:

- **Power mode:** `nvpmodel -m 0` (MAXN mode) — unlocks all CPU and GPU cores at full clock.
- **Clock locking:** `jetson_clocks` pins CPU/GPU/EMC clocks to their maximum supported frequencies.
- A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clock locking persists across reboots.

### Network Configuration

Ethernet interface `eno1` is managed via NetworkManager under the connection profile **"Wired connection 1"**, configured for DHCP (method4: auto). A Pi-hole DHCP reservation is expected to provide a stable IP assignment.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning |
| `tune-agx-architect.yml` | Inference tuning & model config |

#### Baseline Setup (`setup-agx-orin.yml`)

Executed with `become: true` (root). Key tasks:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
2. **Network** — configure `eno1` via `nmcli` for DHCP; reload connection if changed.
3. **System updates** — `apt upgrade: safe` with 1-hour cache TTL.
4. **Package install** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
5. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
6. **Power mode** — sets MAXN via `nvpmodel -m 0`.
7. **Clock lock service** — deploys `jetson-clocks.service` and enables it.
8. **Docker** — ensures Docker daemon is started and enabled.

#### Architect Tuning (`tune-agx-architect.yml`)

Targets the `llama-server` specifically for the Architect (tier-2) role:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

Tasks:

1. **Power/clocks** — re-applies `nvpmodel -m 0` and `jetson_clocks` (idempotent).
2. **Systemd unit** — deploys `/etc/systemd/system/llama-server.service` with description *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"*, ordered `After=network.target`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Drift & Registration

The node is currently **not registered** (`registered: false`) in the IaC inventory and reports **unreachable** at discovery time. All service and role definitions represent **operator-authored intent** (defined state). When the node comes back online, discovery will refresh the `detected` block and drift should resolve to `none` if reality matches intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all major computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents into an LLM prompt to improve accuracy |
| **GGUF** | GPT-Generated Unified Format — file format for storing quantized LLM weights used by llama.cpp |
| **UD-IQ4_XS** | Quantization scheme (Ultra-Dense 4-bit eXtreme Small) — compresses model weights to reduce memory usage |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU programming |
| **MAXN** | Maximum Performance power mode on Jetson — enables all CPU/GPU cores at full clock speed |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:33 AM EST.*
