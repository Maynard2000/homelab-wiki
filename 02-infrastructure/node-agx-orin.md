# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — Qdrant vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to 4-bit using Unsloth Dynamic IQ4_XS. The model is split into two GGUF shards:

- `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf`

Model path: `/opt/models/UD-IQ4_XS/`

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

A dedicated `jetson-clocks.service` ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Playbooks

Two Ansible playbooks manage `agx-orin`:

#### 1. `setup-agx-orin.yml` — Baseline Configuration

This playbook performs initial node provisioning:

| Task | Detail |
|---|---|
| Passwordless sudo | Grants `maynard` NOPASSWD via `/etc/sudoers.d/maynard` |
| Network config | Sets `Wired connection 1` on `eno1` for Pi-hole DHCP reservation |
| System packages | Installs curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA environment | Writes `/etc/profile.d/cuda.sh` with PATH and LD_LIBRARY_PATH |
| Power mode | Runs `nvpmodel -m 0` (MAXN) |
| Clock locking | Creates and enables `jetson-clocks.service` |
| Docker | Ensures Docker service is started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook configures `llama-server` for the Architect (tier-2) role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind address | `0.0.0.0:8080` |
| Context size | 65,536 tokens |

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` to ensure maximum performance before deploying the systemd unit.

### Systemd Unit: `llama-server.service`

The deployed unit file at `/etc/systemd/system/llama-server.service`:

- **Description:** llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
- **Ordering:** `After=network.target`
- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Network:** Binds to `0.0.0.0:8080`
- **Context:** 65,536 tokens

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (OpenAI-compatible) |

### Network Identity

The node connects via `eno1` with DHCP managed through Pi-hole reservations. The `setup-agx-orin.yml` playbook configures the NetworkManager connection named `Wired connection 1` to ensure a stable IP lease for service discovery.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC (System on Chip) module targeting edge AI and robotics workloads. |
| **aarch64** | The 64-bit ARM instruction set architecture, used by the Jetson's CPU. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically on a network. |
| **GGUF** | A binary file format for storing model weights used by llama.cpp; supports quantized models. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **IQ4_XS** | A 4-bit quantization scheme (Extra Small variant) that reduces model size with minimal quality loss. |
| **LD_LIBRARY_PATH** | An environment variable telling the Linux dynamic linker where to find shared libraries. |
| **LLM** | Large Language Model — a neural network trained on text, capable of generation and reasoning. |
| **MAXN** | NVIDIA Jetson's maximum-performance power mode (mode 0), unlocking all hardware resources. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:17 PM EST.*
