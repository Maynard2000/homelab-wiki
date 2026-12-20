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

A future **vision-model** service is planned (on-demand, port/unit TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a two-shard GGUF model quantized with UD-IQ4_XS. Key runtime parameters from the tuning playbook:

| Parameter | Value |
|---|---|
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

### Power & Clock Configuration

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time service** (`jetson-clocks.service`) — a oneshot systemd unit that runs `/usr/bin/jetson_clocks` after `multi-user.target`, ensuring clocks stay locked across reboots.
2. **Playbook enforcement** — the `tune-agx-architect.yml` playbook re-applies `nvpmodel -m 0` and `jetson_clocks` on every run.

### CUDA Environment

CUDA paths are configured via `/etc/profile.d/cuda.sh`:

```
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**`setup-agx-orin.yml`** — Baseline provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up `Wired connection 1` (interface `eno1`) via `nmcli` for DHCP reservation with Pi-hole
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment variables
- Sets MAXN power mode and creates `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** — Inference tuning:

- Re-applies MAXN power mode and locked clocks
- Deploys the `llama-server.service` systemd unit configured for the Architect role (Qwen4-35B, 65K context, bind `0.0.0.0:8080`)

### Network & Ports

| Port | Service | Purpose |
|---|---|---|
| 6333 | Qdrant | Vector DB API |
| 8002 | raphael-rag | RAG retrieval API |
| 8080 | llama-server | LLM inference (OpenAI-compat) |

The node connects via Ethernet on interface `eno1` using NetworkManager (`nmcli`). The connection name is `Wired connection 1` with DHCP (`method4: auto`), relying on a Pi-hole DHCP reservation for stable addressing.

### Drift & Recovery

Since `profile_infra.yaml` reports the node as **unreachable** (`detected: unreachable`, `drift: present`), any configuration changes require the node to come back online before playbooks can execute. The defined state (all three services enabled, Qwen4-35B loaded) is the authoritative target. Once reachable, re-running both playbooks will reconcile any drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its embedded/edge AI developer platforms |
| **ARM64 / aarch64** | A 64-bit processor architecture used in mobile, embedded, and server chips (as opposed to x86_64 used in typical desktops) |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **Docker** | A platform for running applications in lightweight, isolated containers |
| **GGUF** | A file format for storing large language models optimized for use with llama.cpp |
| **nvpmodel** | NVIDIA's command-line tool for setting power modes on Jetson devices |
| **jetson_clocks** | A Jetson utility that locks CPU, GPU, and memory clocks to their maximum frequencies |
| **MAXN** | The highest performance power mode on Jetson AGX Orin (mode 0), maximizing clock speeds |
| **nmcli** | Command-line interface for NetworkManager, used to configure network connections |
| **Pi-hole** | A network-level ad blocker that also acts as a DNS server and DHCP server |
| **Qdrant** | An open-source vector database used for storing and searching embeddings |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents to an LLM to improve accuracy |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **UD-IQ4_XS** | A quantization method (Unsloth Dynamic 4-bit Extra Small) that compresses

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:33 PM EST.*
