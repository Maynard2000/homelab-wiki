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

Three services are defined and enabled on the node:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter model quantized to 4-bit with UD (Unsloth Dynamic) quantization, split across two GGUF shards. The model path on disk is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binary lives at `/opt/llama.cpp/build/bin/llama-server` and binds to `0.0.0.0:8080` with a **65,536-token context window**, enabling deep multi-step reasoning that the tier-1 node's smaller model cannot handle.

### Power & Performance Tuning

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and `jetson_clocks` to ensure maximum GPU and CPU clock speeds for inference workloads. A dedicated `jetson-clocks.service` systemd unit applies the clock lock at every boot.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | Inference tuning, llama-server unit |

**`setup-agx-orin.yml`** performs initial provisioning:

- Configures passwordless sudo for the `maynard` user
- Sets up `Wired connection 1` (interface `eno1`) via `nmcli` for DHCP reservation with Pi-hole
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment variables in `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH and `/usr/local/cuda/lib64` to LD_LIBRARY_PATH)
- Sets Jetson power mode to MAXN and creates `jetson-clocks.service` for boot-time clock locking
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** configures the inference role:

- Re-applies MAXN power mode and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit with the Architect model configuration (Qwen4-35B, 65536 context, bind `0.0.0.0:8080`)

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | enabled at boot |
| `raphael-rag.service` | long-running | enabled at boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

### Connectivity Notes

The node is **not registered** in the inventory (`registered: false`) and is currently **unreachable** during discovery scans. SSH access uses the standard port defined in `inventory.json`. Once online, the three services should be reachable on their respective ports for inference and RAG queries from the tier-1 node and downstream consumers.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's Automotive/Edge GPU eXperience line — the Jetson AGX Orin is the high-end module in that family |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp for storing quantized model weights |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math workloads like neural network inference |
| **LD_LIBRARY_PATH** | Environment variable telling the Linux dynamic linker where to find shared libraries (`.so` files) |
| **LLM** | Large Language Model — a neural network trained on text that can generate, reason about, and summarize language |
| **MAXN** | Maximum Performance — the highest power mode on Jetson devices, unlocking all CPU/GPU cores at peak clocks |
| **nGPU** | NVIDIA GPU — the kernel-level driver interface for NVIDIA graphics hardware on Tegra/ARM platforms |
| **nmcli** | Network Manager Command Line Interface — tool for configuring network connections on Linux |
| **nvpmodel** | NVIDIA Power Model — utility to switch between predefined power/clock profiles on Jetson hardware |
| **PATH** | Environment variable listing directories the shell searches for executable programs |
| **Pi-hole** | Network-level ad blocker that also acts as a DNS server and DHCP manager |
| **Qdrant** | An open-source vector database optimized for storing and searching embeddings (high-dimensional arrays) |
| **RAG** | Retrieval-Augmented Generation — a

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:32 PM EST.*
