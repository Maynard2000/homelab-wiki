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
| llama-server | 8080 | `llama-server.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| qdrant | 6333 | `qdrant.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to 4-bit using the UD-IQ4_XS method. The model is split across two GGUF shards:

- `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf`

Model path: `/opt/models/UD-IQ4_XS/`

Binary path: `/opt/llama.cpp/build/bin/llama-server`

Context window: **65,536 tokens** — enabling deep multi-step reasoning and long-document analysis.

### Power & Performance Tuning

The node is locked to maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum performance, all CPU cores and GPU clocks unlocked).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks at their maximum frequencies, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` systemd unit (oneshot, `RemainAfterExit=yes`, `WantedBy=multi-user.target`).

### Network Configuration

The Ethernet interface (`eno1`) is configured via NetworkManager (`nmcli`) with DHCP (`method4: auto`). The connection name is **"Wired connection 1"**, set up for a Pi-hole DHCP reservation so the node receives a stable IP address.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline node provisioning |
| `tune-agx-architect.yml` | Inference tuning & llama-server deploy |

#### `setup-agx-orin.yml` — Baseline Configuration

This playbook performs initial node setup:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Ethernet DHCP** configuration on `eno1` (Wired connection 1)
3. **System updates** — apt cache refresh + safe upgrades
4. **Package installs** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
5. **CUDA environment** — `/etc/profile.d/cuda.sh` sets `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
6. **Power mode** — `nvpmodel -m 0` (MAXN)
7. **Clock locking** — deploys and enables `jetson-clocks.service`
8. **Docker** — ensures Docker daemon is started and enabled

#### `tune-agx-architect.yml` — Architect Role Tuning

This playbook configures `llama-server` for the tier-2 deep strategist role:

1. **Power lock** — re-applies `nvpmodel -m 0` and `jetson_clocks`
2. **Systemd unit deploy** — writes `/etc/systemd/system/llama-server.service` with:
   - Description: `llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)`
   - Binds to `0.0.0.0:8080`
   - Context size: `65536`
   - Model: first shard of Qwen4-35B-A3B-UD-IQ4_XS
   - Runs as user `maynard`
   - `After=network.target`

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector store) | HTTP/gRPC |

### Drift & Recovery

The node currently reports `drift: present` with `detected: unreachable`. This means discovery cannot confirm the defined services are running. The defined state (`active`) remains the authoritative intent. Once the node is back online, re-running discovery should reconcile detected state with defined state and clear drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules (e.g., Jetson AGX Orin) |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to network devices |
| **GGUF** | A binary file format for storing large language models, optimized for use with llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math workloads |
| **LD_LIBRARY_PATH** | Environment variable telling the Linux dynamic linker where to find shared libraries |
| **LLM** | Large Language Model — a neural network trained on text, capable of generation and reasoning |
| **MAXN** | Maximum Power Now — the highest performance power mode on Jetson devices (`nvp

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:59 PM EST.*
