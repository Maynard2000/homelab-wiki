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

Three services are defined and enabled on the node:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Model Configuration

The `llama-server` instance is tuned for the **Architect** role via the `tune-agx-architect.yml` playbook:

| Setting | Value |
|---|---|
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

The model is a two-shard GGUF; the loaded model reported in `profile_infra.yaml` confirms `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080.

### Power & Performance Tuning

The node runs at maximum performance through two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum performance).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies.

Both are applied at baseline setup and re-applied by the tuning playbook. A dedicated `jetson-clocks.service` systemd unit ensures clocks are locked on every boot.

---

## Deployment & Wiring

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The baseline playbook configures the node from scratch:

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | `eno1` via `nmcli`, DHCP reservation through Pi-hole |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets `PATH` and `LD_LIBRARY_PATH` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot, `WantedBy=multi-user.target`) |
| Docker | Started and enabled |

### Architect Tuning Playbook (`tune-agx-architect.yml`)

This playbook deploys the production `llama-server.service` unit:

- **Power:** Re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying.
- **Systemd unit:** Writes `/etc/systemd/system/llama-server.service` with description *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"*, ordered `After=network.target`.
- **Service user:** Runs as `maynard`.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (Qwen4-35B) |

### Drift & Recovery

The node currently reports `drift: present` with `detected: unreachable`. When the node comes back online, discovery will re-populate the `detected` roles and services. The RAG knowledge hits show a prior healthy state where all three services were running and the Qwen4 model was loaded — this confirms the defined intent is correct and the drift is a connectivity issue, not a configuration mismatch.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules (Advanced GPU eXperience). |
| **ARM64 / aarch64** | A 64-bit processor architecture originally designed for mobile/embedded devices; the Jetson AGX Orin uses this instead of x86. |
| **CUDA** | NVIDIA's parallel computing platform and API that lets software use the GPU for general-purpose processing. |
| **Docker** | A platform for running applications in lightweight, isolated containers. |
| **GGUF** | A file format for storing large language models optimized for use with llama.cpp. |
| **GPU** | Graphics Processing Unit — a specialized processor excellent at parallel math, used here for AI inference. |
| **IQ4_XS** | A quantization method (4-bit with extra-small block size) that shrinks model files while preserving quality. |
| **LLM** | Large Language Model — an AI model trained on text that can generate, reason about, and summarize language. |
| **MAXN** | The maximum-performance power mode on Jetson devices (`nvpmodel -m 0`), unlocking all CPU/GPU cores at full clock. |
| **nGPU** | NVIDIA GPU — the integrated graphics/accelerator hardware on the Jetson SoC. |
| **nmcli** | Command-line tool for controlling NetworkManager (network connections) on Linux. |
| **nvpmodel** | NVIDIA's command-line utility for setting power/clock profiles on Jetson devices. |
| **Pi-hole** | A network-level ad blocker that also acts as a DHCP server — used here for static IP reservations. |
| **Qdrant** | An open-source

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:16 PM EST.*
