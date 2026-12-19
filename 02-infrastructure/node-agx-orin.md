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

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split into two GGUF shards. The model file resides at:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

Key inference parameters (from the tuning playbook):

- **Context size:** 65,536 tokens
- **Bind address:** `0.0.0.0:8080`
- **Binary path:** `/opt/llama.cpp/build/bin/llama-server`
- **Service user:** `maynard`

### Power & Performance Tuning

The node is locked to maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum performance).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies.

A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config |
| `tune-agx-architect.yml` | Inference tuning |

**`setup-agx-orin.yml`** performs initial provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up `Wired connection 1` (interface `eno1`) via DHCP for Pi-hole reservation
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment variables in `/etc/profile.d/cuda.sh`
- Sets MAXN power mode and deploys `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** deploys the inference stack:

- Re-applies `nvpmodel -m 0` and `jetson_clocks`
- Writes the `llama-server.service` systemd unit with the Architect-role configuration (Qwen4-35B, 65k context, CUDA-enabled)

### Systemd Units

| Unit | Trigger | Function |
|---|---|---|
| `jetson-clocks.service` | Boot (oneshot) | Lock clocks to max |
| `llama-server.service` | Boot (persistent) | CUDA inference server |
| `qdrant.service` | Boot (persistent) | Vector DB |
| `raphael-rag.service` | Boot (persistent) | RAG API |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP (vector ops) |
| 8002 | raphael-rag | HTTP (API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Network

The node uses interface `eno1` with DHCP (managed by NetworkManager). A Pi-hole DHCP reservation provides a stable IP assignment. SSH access uses the standard port configured in inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance embedded Jetson modules |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the Jetson's CPU instruction set |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated workloads |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically |
| **GGUF** | A file format for storing quantized language models used by llama.cpp |
| **GPU** | Graphics Processing Unit — massively parallel processor for AI/math workloads |
| **nvgpu** | NVIDIA's kernel-level GPU driver module on Jetson platforms |
| **nvpmodel** | NVIDIA command-line tool to set power/performance modes on Jetson devices |
| **MAXN** | Maximum Performance mode (mode 0) — all CPU/GPU cores at full clock |
| **Pi-hole** | Network-level ad blocker that also acts as a DHCP server |
| **Qdrant** | An open-source vector similarity search engine (database) |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved documents |
| **SoC** | System on a Chip — all computing components integrated onto one chip |
| **systemd** | The init system and service manager on modern Linux distributions |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit Extra Small) reducing model size |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum frequency |
| **Drift** | Mismatch between defined intent and detected reality in IaC |
| **Tier-2 deep strategist** | Role designation: handles complex, high-context reasoning tasks |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:51 PM EST.*
