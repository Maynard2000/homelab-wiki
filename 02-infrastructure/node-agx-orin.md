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

| Service | Port | Unit File | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS** — a 35-billion-parameter model quantized to UD-IQ4_XS format, split across two GGUF shards (`00001-of-00002`). The model path on disk is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binary lives at `/opt/llama.cpp/build/bin/llama-server` and binds to `0.0.0.0:8080` with a **65,536-token context window**, making it suitable for long-context architectural reasoning and multi-step planning tasks.

### Power & Performance Tuning

The node runs at **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` systemd unit (oneshot, `RemainAfterExit=yes`), and re-applied during the `tune-agx-architect.yml` playbook run.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**`setup-agx-orin.yml`** — Baseline provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up `Wired connection 1` (interface `eno1`) via `nmcli` for DHCP reservation compatibility with Pi-hole
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) in `/etc/profile.d/cuda.sh`
- Sets power mode to MAXN and creates `jetson-clocks.service` for boot-time clock locking
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** — Inference role tuning:

- Re-applies `nvpmodel -m 0` and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit with the Architect-role configuration (Qwen4-35B model, 65536 context, bind `0.0.0.0:8080`)

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (Qwen4-35B) |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | enabled at boot |
| `raphael-rag.service` | long-running | enabled at boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

### Drift & Remediation

The node is currently **unreachable** at discovery time (`detected: []` for both roles and services). The defined intent in `profile_infra.yaml` is authoritative. Once the node comes back online, a discovery refresh should reconcile detected state against defined state. If drift persists, re-run `setup-agx-orin.yml` followed by `tune-agx-architect.yml` to restore the full stack.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules (Advanced GPU eXperience). |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **GGUF** | A binary file format for storing large language models optimized for use with llama.cpp; supports quantization and memory-mapped loading. |
| **GPU** | Graphics Processing Unit — a specialized electronic circuit designed to rapidly manipulate and alter memory to accelerate matrix/vector math, repurposed for AI inference. |
| **LD_LIBRARY_PATH** | An environment variable telling the Linux dynamic linker where to search for shared libraries at runtime. |
| **LLM** | Large Language Model — a neural network trained on massive text corpora to generate and reason about human language. |
| **MAXN** | NVIDIA Jetson's maximum-performance power mode (mode 0), enabling all CPU/GPU cores at full clock speed. |
| **nGPU** | NVIDIA GPU — the integrated graphics/accelerator hardware on the Jetson SoC. |
| **nmcli** | Network Manager Command Line Interface — a tool for managing network connections on Linux systems using NetworkManager. |
| **nvpmodel** | NVIDIA's power-model utility for Jetson devices; switches between predefined power/performance profiles. |
| **Qdrant** | An open-source vector similarity search engine used for storing and querying embedding vectors in RAG pipelines. |
| **RAG** |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:47 AM EST.*
