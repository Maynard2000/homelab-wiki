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

### Running Services

Three systemd-managed services run on `agx-orin`, all confirmed active with zero drift:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| Qdrant | 6333 | `qdrant.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |

The **llama-server** is the primary inference endpoint, currently loaded with `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. It binds to `0.0.0.0:8080` and serves the OpenAI-compatible API used by downstream tooling.

**Qdrant** on port 6333 provides the vector database for the RAG pipeline. The **raphael-rag** API on port 8002 sits in front of Qdrant, handling embedding queries and context retrieval for the inference layer.

### Model Configuration

The `tune-agx-architect.yml` playbook defines the llama-server parameters:

| Parameter | Value |
|---|---|
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Context size | 65,536 tokens |
| Bind | `0.0.0.0:8080` |
| Service user | `maynard` |

The model uses **[UD-IQ4_XS](/glossary#ud-iq4-xs)** quantization — a 4-bit importance-weighted scheme that compresses the 35B-parameter Qwen4 [MoE](/glossary#moe) model into two [GGUF](/glossary#gguf) shards while preserving reasoning quality. The 65K context window enables multi-step chain-of-thought reasoning that the tier-1 node's smaller model cannot sustain.

### Power & Clock Management

The Jetson is locked to maximum performance through two mechanisms:

1. **`nvpmodel -m 0`** — sets the power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins all clocks to their maximum frequency, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot unit, `RemainAfterExit=yes`) and re-applied by the tuning playbook on demand.

---

## Deployment & Wiring

### Baseline Setup (`setup-agx-orin.yml`)

The initial provisioning playbook configures the node from a fresh JetPack install:

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for user `maynard` |
| Network | `eno1` via "Wired connection 1" (DHCP, Pi-hole reservation) |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power | MAXN mode + `jetson-clocks.service` at boot |
| Docker | Started and enabled |

### Systemd Units

The **llama-server.service** unit is deployed by `tune-agx-architect.yml` to `/etc/systemd/system/llama-server.service`. It runs after `network.target`, executes the llama.cpp binary with the architect-role parameters (65K context, bound to all interfaces), and runs under the `maynard` user account.

The **jetson-clocks.service** is a [oneshot](/glossary#oneshot) unit installed by the baseline playbook:

```ini
[Unit]
Description=Lock Jetson AGX Orin clocks to maximum performance
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/usr/bin/jetson_clocks
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

### Playbook Execution Order

1. **`setup-agx-orin.yml`** — baseline OS config, packages, CUDA paths, power management, Docker.
2. **`tune-agx-architect.yml`** — deploys the llama-server systemd unit with model path, context size, and bind address; re-applies MAXN power mode and locked clocks.

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation).

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (inference API) | HTTP |
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (RAG API) | HTTP |

### Future Services

A **vision-model** service is planned (state: `on-demand`) but not yet deployed. It will leverage the Jetson's camera interfaces for edge vision inference.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ARM64 / aarch64** | A 64-bit processor architecture used in mobile devices, embedded systems, and servers like the Jetson. Different instruction set from x86_64. |
| **CUDA** | NVIDIA's parallel computing platform and API. Lets software use the GPU for general-purpose computation (not just graphics). |
| **DGUF** | A file format for storing large language models, designed by llama.cpp. Models can be split into multiple shards (parts). |
| **GGUF** | See GGUF above — the model file format used by llama.cpp for quantized inference. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference acceleration. |
| **MoE** |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:54 AM EST.*
