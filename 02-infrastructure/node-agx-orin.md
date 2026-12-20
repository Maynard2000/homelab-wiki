# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/glossary#rag)** pipeline — [Qdrant](/glossary#qdrant) vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

A future **vision-model** service is planned (on-demand) but not yet provisioned.

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split into two GGUF shards. The model file resides at:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binds to `0.0.0.0:8080` with a **65,536-token context window**, enabling deep multi-step reasoning across long documents.

### Power & Performance Tuning

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated systemd unit (`jetson-clocks.service`) ensures clocks are re-applied on every boot.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node setup:

- Configures passwordless sudo for user `maynard`
- Sets up Ethernet (`eno1`, "Wired connection 1") via `nmcli` for DHCP reservation through Pi-hole
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment variables in `/etc/profile.d/cuda.sh`
- Sets Jetson power mode to MAXN
- Creates and enables `jetson-clocks.service` for persistent clock locking
- Ensures Docker is started and enabled

**2. `tune-agx-architect.yml` — Inference Role Tuning**

This playbook deploys the `llama-server` systemd unit configured for the Architect role:

- Ensures MAXN power mode and locked clocks at runtime
- Writes `/etc/systemd/system/llama-server.service` with the full inference configuration
- Sets service user to `maynard`, binary path to `/opt/llama.cpp/build/bin/llama-server`
- Binds to `0.0.0.0:8080` with 65,536 context size

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector DB (RAG store) |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (Qwen4-35B) |

### Systemd Units

| Unit | Trigger | Function |
|---|---|---|
| `jetson-clocks.service` | Boot (oneshot) | Lock CPU/GPU clocks to max |
| `llama-server.service` | Boot (persistent) | CUDA inference server |
| `qdrant.service` | Boot (persistent) | Vector database |
| `raphael-rag.service` | Boot (persistent) | RAG retrieval API |

### Connectivity Notes

The node is currently **unreachable** at discovery time (`drift: present`). When online, it exposes all three services on the ports listed above. The Ethernet interface (`eno1`) is configured for DHCP with a Pi-hole reservation, ensuring a stable IP for service discovery and Ansible targeting.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's "Automotive-grade eXcellence" product line for embedded GPU computing |
| **SoC** | System on a Chip — all core computing components integrated onto a single chip |
| **GGUF** | A file format for storing quantized language models used by llama.cpp |
| **UD-IQ4_XS** | A quantization scheme (Unsloth Dynamic 4-bit, Extra Small) reducing model size while preserving quality |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved knowledge from a vector store |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated computation |
| **nvgpu** | NVIDIA's kernel-level GPU driver module for Jetson devices |
| **MAXN** | Maximum Performance power mode on Jetson — all CPU/GPU cores at full clock |
| **nvpmodel** | NVIDIA's command-line tool for setting power modes on Jetson devices |
| **jetson_clocks** | NVIDIA utility that locks all clocks (CPU, GPU, memory) to maximum frequency |
| **nmcli** | Command-line interface for NetworkManager, used to configure network connections |
| **systemd** | The init system and service manager for Linux; manages unit files for services |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks) |
| **context window** | The maximum number of tokens (word fragments) an LLM can consider at once |
| **drift** | Discrepancy between defined intent (desired state) and detected reality (actual state) |
| **tier-2-deep-strategist** | Role designation: handles complex, multi-step reasoning tasks requiring large context |
| **edge AI worker** | Role designation: performs AI inference at the network edge rather than in the cloud |
|

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:15 AM EST.*
