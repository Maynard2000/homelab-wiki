# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/glossary#rag)** pipeline (Qdrant vector store + raphael-rag API), serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### Inference Model

The `llama-server` instance loads:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model served via llama.cpp compiled with CUDA support. The model runs at **65,536-token context** (`ctx_size: 65536`), bound to `0.0.0.0:8080`.

### Power & Clock Configuration

The node is locked to **maximum performance**:

- `nvpmodel -m 0` — sets MAXN power mode (all CPU/GPU cores active)
- `jetson_clocks` — locks CPU, GPU, and memory clocks to maximum frequencies

A dedicated `jetson-clocks.service` ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS configuration |
| `tune-agx-architect.yml` | Inference tuning & model serving |

#### Baseline Setup (`setup-agx-orin.yml`)

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Network** — configures `Wired connection 1` on interface `eno1` with DHCP (auto), intended for Pi-hole DHCP reservation
3. **Packages** — installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
4. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
5. **Power mode** — sets MAXN via `nvpmodel -m 0`
6. **Clock lock service** — creates and enables `jetson-clocks.service` (oneshot, runs `jetson_clocks` at boot)
7. **Docker** — ensures Docker daemon is started and enabled

#### Architect Tuning (`tune-agx-architect.yml`)

1. **Power/clocks** — re-applies `nvpmodel -m 0` and `jetson_clocks` (idempotent)
2. **llama-server systemd unit** — deploys `/etc/systemd/system/llama-server.service` with:
   - Binary: `/opt/llama.cpp/build/bin/llama-server`
   - Model: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
   - Bind: `0.0.0.0:8080`
   - Context: 65,536 tokens
   - Service user: `maynard`

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Service Dependencies

The inference stack has a clear dependency chain:

```
Qdrant (6333) → raphael-rag (8002) → llama-server (8080)
```

 Raphael-rag queries Qdrant for context retrieval, then passes augmented prompts to llama-server for generation. All three must be running for the full RAG-augmented inference pipeline to function.

### Drift & Remediation

Current state shows `drift: present` with `detected: unreachable`. This means discovery cannot confirm the defined services are running. Once the node comes back online, re-running both playbooks will reconcile any configuration drift. The `tune-agx-architect.yml` playbook is idempotent and safe to re-apply.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson modules (Advanced GPU eXperience) |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to network devices |
| **GGUF** | GPT-Generated Unified Format — a binary format for storing quantized language models used by llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math workloads |
| **IQ4_XS** | A quantization scheme (importance-aware 4-bit extra-small) reducing model size while preserving quality |
| **LLM** | Large Language Model — a neural network trained on text to generate and reason about language |
| **MAXN** | Maximum Performance power mode on Jetson devices — unlocks all CPU/GPU cores at full clock |
| **nvpmodel** | NVIDIA power management CLI tool for setting power modes on Jetson hardware |
| **Pi-hole** | A network-level ad blocker that acts as a DNS server for the local network |
| **Qdrant** | An open-source vector similarity search engine used for storing and querying embeddings |
| **RAG** | Retrieval-Augmented Generation — a technique that fetches relevant documents before prompting an LLM, improving factual accuracy |
| **SoC** | System on Chip —

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:38 AM EST.*
