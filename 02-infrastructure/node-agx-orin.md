# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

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

## Configuration

### Services & Ports

Three systemd-managed services run on `agx-orin`, all confirmed active with zero drift:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

The **llama-server** on port 8080 is currently serving `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. A future **vision-model** service is planned (state: on-demand) but not yet provisioned.

### Model Configuration

The `tune-agx-architect.yml` playbook defines the inference parameters:

| Parameter | Value |
|---|---|
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

The model uses **[UD-IQ4_XS](/glossary#ud-iq4-xs)** quantization — a 4-bit importance-weighted scheme that compresses the 35B-parameter Qwen4 model into two [GGUF](/glossary#gguf) shards while preserving reasoning quality. The 65K context window enables long-chain-of-thought reasoning that the tier-1 node's smaller model cannot match.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU cores and GPU clocks unlocked)
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks at their maximum frequencies

These are applied both at tune time and persisted across reboots via a dedicated `jetson-clocks.service` (created by the baseline setup playbook).

---

## Deployment & Wiring

### Baseline Setup (`setup-agx-orin.yml`)

The Ansible playbook `setup-agx-orin.yml` provisions the node from a fresh state:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Network** — configures `eno1` with DHCP (connection name "Wired connection 1") for Pi-hole DNS reservation
3. **Package install** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
4. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
5. **Power mode** — sets MAXN via `nvpmodel -m 0`
6. **Clock lock service** — creates and enables `jetson-clocks.service` (oneshot, runs `jetson_clocks` at boot)
7. **[Docker](/glossary#docker)** — ensures Docker daemon is started and enabled

### Inference Tuning (`tune-agx-architect.yml`)

The tuning playbook deploys the production systemd unit for `llama-server`:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target
```

Key deployment details:
- Unit file written to `/etc/systemd/system/llama-server.service`
- Runs as user `maynard`
- Binds to all interfaces (`0.0.0.0:8080`) for network access from other homelab nodes
- Context size set to 65,536 tokens

### Playbook Execution Order

| Order | Playbook | Purpose |
|---|---|---|
| 1 | `setup-agx-orin.yml` | Baseline OS, packages, CUDA, power |
| 2 | `tune-agx-architect.yml` | Model serving, systemd unit, clocks |

### Network Access

The node is reachable via [SSH](/glossary#ssh) on its configured port (from inventory). Services are exposed on the local network:

| Service | Access |
|---|---|
| llama-server | `http://<agx-orin-ip>:8080` |
| raphael-rag | `http://<agx-orin-ip>:8002` |
| qdrant | `http://<agx-orin-ip>:6333` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC module combining ARM CPU cores with a GPU capable of AI acceleration |
| **aarch64** | 64-bit ARM architecture (also called ARM64); the instruction set used by the Jetson's CPU |
| **SoC** | System on a Chip — all major components (CPU, GPU, memory controller) integrated into one package |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for quantized LLM weights |
| **UD-IQ4_XS** | A 4-bit quantization scheme using importance weighting; compresses model weights while minimizing quality loss |
| **Context size** | Maximum number of tokens (words/fragments) the model can "see" in a single prompt + response window |
| **nvpmodel** | NVIDIA command-line tool to set power modes on Jetson devices (mode 0 = MAXN = maximum performance) |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks at maximum frequency

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:56 AM EST.*
