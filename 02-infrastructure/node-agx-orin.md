# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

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

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

The loaded model on port 8080 is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, confirming the two-shard quantized model is active.

### llama-server Configuration

The `tune-agx-architect.yml` playbook deploys the systemd unit with these key parameters:

| Setting | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

The playbook also locks the Jetson to **MAXN power mode** (`nvpmodel -m 0`) and runs `jetson_clocks` to pin CPU/GPU clocks at maximum frequency, ensuring consistent inference throughput.

### Baseline Setup

The `setup-agx-orin.yml` playbook handles initial provisioning:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** configured on `eno1` with DHCP (connection name: "Wired connection 1") for Pi-hole DNS reservation
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH and lib64 to LD_LIBRARY_PATH)
- **Power mode** set to MAXN (mode 0) with a dedicated `jetson-clocks.service` oneshot unit that locks clocks on every boot
- **Docker** enabled and started
- **Baseline packages** installed: curl, git, htop, tmux, cmake, build-essential, python3-venv

---

## Deployment & Wiring

### Ports

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference API (OpenAI-compatible) |
| 8002 | raphael-rag | RAG retrieval API |
| 6333 | qdrant | Vector database |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | network.target |
| `raphael-rag.service` | long-running | enabled |
| `qdrant.service` | long-running | enabled |
| `jetson-clocks.service` | oneshot | multi-user.target |

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline: sudo, network, CUDA, power, Docker |
| `tune-agx-architect.yml` | Deploy llama-server unit, lock clocks, set model |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation). The tune playbook re-deploys the systemd unit file to `/etc/systemd/system/llama-server.service` with the full Architect-role configuration including the 65K context window.

### Future Services

A **vision-model** service is planned (port and unit defined as inventory variables) with state `on-demand`, meaning it will be started only when vision inference tasks are dispatched rather than running continuously.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads |
| **nvgpu** | NVIDIA GPU kernel driver namespace on Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — pattern where an LLM fetches relevant documents from a vector store before answering |
| **Qdrant** | Open-source vector database used for storing and querying embeddings |
| **API** | Application Programming Interface — how services communicate over the network |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform for GPU-accelerated computing |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for quantized LLMs |
| **UD-IQ4_XS** | Ultra-Dense 4-bit quantization with extra-small block size — reduces model size while preserving quality |
| **Context size** | Maximum number of tokens the model can "see" at once (65,536 here) |
| **MAXN** | Maximum Performance mode on Jetson — unlocks all CPU/GPU cores at highest clocks |
| **nvpmodel** | NVIDIA power-model CLI tool for setting Jetson performance modes |
| **jetson_clocks** | Utility that pins all clocks to their maximum frequency for sustained performance |
| **systemd** | Init system and service manager on Linux — handles boot, service lifecycle |
| **oneshot** | Systemd service type that runs once and exits (used for boot-time tasks) |
| **Docker** | Container platform for packaging and running applications in isolated environments |
| **aarch64** | 64-bit ARM architecture — the instruction set used by the Jetson's CPU |
| **DHCP** | Dynamic Host Configuration Protocol — automatic IP address assignment |
| **Pi-hole** | Network-level ad blocker that

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:24 AM EST.*
