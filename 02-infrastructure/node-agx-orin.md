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

A future **vision-model** service is planned (on-demand state) but not yet provisioned.

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split across two GGUF shards. The primary shard path is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binds to `0.0.0.0:8080` with a context window of **65,536 tokens**, enabling long-form reasoning and multi-step chain-of-thought workloads.

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0) with clocks locked via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`, ensuring maximum clock speeds persist across reboots.
2. **Ansible playbook** (`tune-agx-architect.yml`) — re-applies `nvpmodel -m 0` and `jetson_clocks` during tuning runs, guaranteeing the node stays at peak performance even after manual intervention.

### CUDA Environment

CUDA paths are configured via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

This ensures all user sessions and systemd services can locate CUDA binaries and shared libraries without additional configuration.

---

## Deployment & Wiring

### Network Configuration

The node's Ethernet interface (`eno1`) is managed via NetworkManager under the connection profile **"Wired connection 1"**. It uses DHCP (method4: auto) with a Pi-hole DHCP reservation ensuring a stable IP assignment. The baseline playbook (`setup-agx-orin.yml`) configures this connection and reloads it if changes are detected.

### Service User & Paths

| Setting | Value |
|---|---|
| Service user | `maynard` |
| llama binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model directory | `/opt/models/UD-IQ4_XS/` |
| Bind address | `0.0.0.0:8080` |

### Systemd Unit: llama-server

The `llama-server.service` unit is deployed by the `tune-agx-architect.yml` playbook to `/etc/systemd/system/llama-server.service`. It is configured to start after `network.target` and runs the llama.cpp CUDA inference server with the Architect role model.

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline: sudo, network, apt packages, CUDA paths, power mode, Docker |
| `tune-agx-architect.yml` | Inference tuning: MAXN clocks, llama-server systemd unit deployment |

The baseline playbook installs essential packages (`curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`), configures passwordless sudo for the `maynard` user, and ensures Docker is started and enabled.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant vector store | HTTP/gRPC |
| 8002 | raphael-rag API | HTTP |
| 8080 | llama-server (LLM) | HTTP |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line designation for high-performance embedded Jetson modules |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to network devices |
| **GGUF** | A binary file format optimized for storing and distributing quantized language models (used by llama.cpp) |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math workloads |
| **LD_LIBRARY_PATH** | Environment variable telling the dynamic linker where to find shared libraries at runtime |
| **LLM** | Large Language Model — a neural network trained on text to generate and reason about language |
| **MAXN** | Maximum Performance mode on Jetson devices — unlocks all CPU/GPU cores at highest clocks |
| **nvgpu** | NVIDIA GPU kernel driver for Tegra/SoC-based platforms |
| **Pi-hole** | Network-level ad blocker that also acts as a DNS server and DHCP manager |
| **Qdrant** | An open-source vector database optimized for similarity search and embedding storage |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an LLM to ground its responses |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on one die |
| **systemd** | The default init system and service manager on most modern Linux distributions |
| **UD-IQ4_XS** | A quantization format (Unsloth Dynamic 4-bit Extra

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:03 AM EST.*
