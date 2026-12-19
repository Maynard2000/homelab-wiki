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
| llama-server | 8080 | `llama-server.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| qdrant | 6333 | `qdrant.service` | enabled |

A future **vision-model** service is planned (on-demand state) but not yet provisioned.

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to 4-bit using Unsloth Dynamic IQ4_XS. The model is split into two GGUF shards (`00001-of-00002`), with the primary shard stored at:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binds to `0.0.0.0:8080` with a **65,536-token context window**, enabling deep multi-step reasoning and long-document analysis.

### Power & Performance Tuning

The node runs at maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking.

A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

This playbook performs initial node configuration:

| Task | Detail |
|---|---|
| Passwordless sudo | Grants `maynard` full NOPASSWD sudo |
| Network | Configures `eno1` via `nmcli` for DHCP (Pi-hole reservation) |
| Packages | Installs curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA paths | Sets `PATH` and `LD_LIBRARY_PATH` in `/etc/profile.d/cuda.sh` |
| Power mode | Runs `nvpmodel -m 0` for MAXN |
| Clock lock | Creates `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) |
| Docker | Ensures Docker daemon is started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook configures `llama-server` for the Architect role:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

The playbook first ensures MAXN power mode and locked clocks, then deploys the systemd unit file to `/etc/systemd/system/llama-server.service`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector DB) | HTTP/gRPC |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `llama-server.service` | long-running | CUDA inference server |
| `raphael-rag.service` | long-running | RAG retrieval API |
| `qdrant.service` | long-running | Vector similarity store |
| `jetson-clocks.service` | oneshot | Lock clocks at boot |

### Drift & Remediation

Since `profile_infra.yaml` reports the node as **unreachable** with `drift: present`, the defined service state (all three services enabled) represents the intended configuration. Once connectivity is restored, a discovery pass should confirm alignment. If drift persists, re-running `tune-agx-architect.yml` will redeploy the systemd unit and re-apply power tuning.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line designation for high-performance Jetson embedded modules |
| **GGUF** | A binary file format for storing quantized LLM weights, used by llama.cpp |
| **GPU** | Graphics Processing Unit — parallel compute hardware for AI workloads |
| **IQ4_XS** | A 4-bit quantization scheme (Extra Small) that reduces model size with minimal quality loss |
| **LLM** | Large Language Model — neural network trained on text for generation/reasoning |
| **MAXN** | Maximum Performance power mode on Jetson devices (mode 0) |
| **NOPASSWD** | Sudoers directive allowing passwordless privilege escalation |
| **nvpmodel** | NVIDIA command-line tool to set power/clock profiles on Jetson SoCs |
| **RAG** | Retrieval-Augmented Generation — combining LLM inference with external knowledge retrieval |
| **SoC** | System on Chip — all-in-one processor integrating CPU, GPU

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:13 AM EST.*
