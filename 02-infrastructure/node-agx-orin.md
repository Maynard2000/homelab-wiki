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

Three systemd services are defined and enabled on the node:

| Service | Port | Unit File | State |
|---|---|---|---|
| Qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port/unit TBD via inventory variables).

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter Mixture-of-Experts model quantized to UD-IQ4_XS format, split across two GGUF shards. The model path on disk is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binds to `0.0.0.0:8080` with a **65,536-token context window**, making it suitable for deep multi-step reasoning and long-document analysis.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **nvpmodel -m 0** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at maximum frequency).
- **jetson_clocks** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, eliminating dynamic frequency scaling.

These are applied both at provisioning time and via a dedicated `jetson-clocks.service` oneshot unit that re-applies them on every boot.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage the node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning |
| `tune-agx-architect.yml` | Inference tuning & llama-server deploy |

#### Baseline Setup (`setup-agx-orin.yml`)

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
2. **Ethernet configuration** — `eno1` interface set to DHCP via NetworkManager (`Wired connection 1`), intended for Pi-hole DHCP reservation.
3. **System updates** — apt cache refresh and safe upgrades.
4. **Package installs** — curl, git, htop, tmux, cmake, build-essential, python3-venv.
5. **CUDA environment** — `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
6. **Power mode** — `nvpmodel -m 0` (MAXN) set immediately.
7. **Clock lock service** — `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) runs `jetson_clocks` after `multi-user.target`.
8. **Docker** — ensured started and enabled.

#### Architect Tuning (`tune-agx-architect.yml`)

1. Re-applies `nvpmodel -m 0` and `jetson_clocks` (idempotent).
2. Deploys the `llama-server.service` systemd unit to `/etc/systemd/system/llama-server.service` with the Architect-role configuration (Qwen4-35B model, 65536 context, bind `0.0.0.0:8080`).

### Network Ports

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP/gRPC |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

### Service User

All inference services run under the `maynard` user account.

### Drift & Reconciliation

The node is currently **unregistered** (`registered: false`) and **unreachable** at discovery time. The `profile_infra.yaml` intent defines it as active with all three services enabled. Once the node comes back online, a discovery pass will reconcile detected state against defined state. The loaded model snapshot (`:8080 -> Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`) is recorded from the last successful observation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's "Automotive/Gaming eXperience" product line for embedded GPU computing |
| **SoC** | System on a Chip — all major computing components integrated onto a single chip |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads |
| **nvgpu** | NVIDIA GPU kernel driver module on Tegra/ARM platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents into an LLM prompt to ground responses in real data |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for quantized LLM weights |
| **UD-IQ4_XS** | "Ultra-Dense Improved Quantization, 4-bit eXtra Small" — a high-efficiency quantization scheme reducing model size while preserving quality |
| **MoE** | Mixture of Experts — architecture where only a subset of model parameters activate per token, enabling large models with lower compute cost |
| **Context window** | Maximum number of tokens (words/fragments) the model can consider at once |
| **systemd** | Linux init system and service manager — handles boot, service lifecycle, and dependencies |
| **oneshot** | A systemd service type that

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:05 PM EST.*
