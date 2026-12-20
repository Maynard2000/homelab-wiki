# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — **Qdrant** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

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

---

## Configuration & Components

### Services

Three systemd services are defined and enabled on `agx-orin`:

| Service | Port | Unit File | State |
|---|---|---|---|
| Qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port/unit TBD in inventory).

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split into two GGUF shards. The model file resides at:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binary is located at `/opt/llama.cpp/build/bin/llama-server`, bound to `0.0.0.0:8080` with a **65,536-token context window** — enabling deep multi-step reasoning that the tier-1 node's 7B model cannot match.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at maximum frequency).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking during inference.

These are applied both at boot (via a dedicated `jetson-clocks.service` oneshot unit) and re-applied during the tuning playbook run.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via NetworkManager for DHCP reservation through Pi-hole
- CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) set in `/etc/profile.d/cuda.sh`
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Docker service started and enabled
- Safe apt upgrades applied

---

## Deployment & Wiring

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | Qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (OpenAI-compat) |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | system boot |
| `raphael-rag.service` | long-running | system boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

The `llama-server.service` unit is deployed by the `tune-agx-architect.yml` playbook via `ansible.builtin.copy` to `/etc/systemd/system/llama-server.service`. It runs as user `maynard` and starts after network is available.

### Ansible Playbooks

| Playbook | Repo | Purpose |
|---|---|---|
| `setup-agx-orin.yml` | lab-runner | Baseline provisioning |
| `tune-agx-architect.yml` | lab-runner | Power/clock tuning + llama-server deploy |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation).

### Drift & Reachability

The node is currently **unregistered** (`registered: false`) and **unreachable** during discovery scans. All three services show `detected: []` — meaning no live state was observed. The defined intent (all services enabled, model loaded) remains the authoritative configuration. Once the node comes back online, a discovery refresh should reconcile detected state against defined state and clear the drift flag.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's "Automotive/Gaming eXperience" product line for embedded GPU compute modules |
| **GGUF** | A binary file format for storing quantized large language models, used by llama.cpp |
| **GPU** | Graphics Processing Unit — a parallel processor optimized for math-heavy workloads |
| **IQ4_XS** | A quantization scheme (importance-weighted 4-bit extra-small) that compresses model weights while preserving accuracy |
| **LLM** | Large Language Model — a neural network trained on text that can generate and reason about language |
| **MAXN** | NVIDIA Jetson's maximum-performance power mode, enabling all CPU/GPU cores at full clock |
| **nvpmodel** | NVIDIA's command-line tool for selecting Jetson power modes |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents into an LLM's context to improve factual accuracy |
| **SoC** | System on a Chip — all computing components integrated onto a single circuit |
| **UD** | "Unsloth Dynamic" — a quantization method by Unsloth that selectively preserves important weights |
| **UD-IQ4_XS** | Combined quantization: Unsloth Dynamic + importance-weighted 4-bit extra-small |
| **jetson_clocks** | NVIDIA utility that locks all Jetson clocks to maximum frequency for sustained performance |

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:01 AM EST.*
