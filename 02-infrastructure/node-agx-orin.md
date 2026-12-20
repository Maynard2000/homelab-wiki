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
| qdrant | 6333 | qdrant.service | enabled |
| raphael-rag | 8002 | raphael-rag.service | enabled |
| llama-server | 8080 | llama-server.service | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Model Configuration

The `llama-server` instance is tuned via the `tune-agx-architect.yml` playbook with these key parameters:

| Parameter | Value |
|---|---|
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Context size | 65,536 tokens |
| Bind | `0.0.0.0:8080` |
| Service user | `maynard` |

The model is a two-shard GGUF file; the loaded model reported in `profile_infra.yaml` confirms `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080.

### Power & Performance Tuning

The node runs at **maximum performance** through two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU/GPU/EMC frequencies to their maximum values, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`, `WantedBy=multi-user.target`) and re-applied idempotently by the `tune-agx-architect.yml` playbook.

---

## Deployment & Wiring

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The initial provisioning playbook configures the node from a fresh state:

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | `eno1` via `nmcli`, DHCP ("Wired connection 1") |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` systemd oneshot |
| Docker | Started and enabled |

### Architect Tuning Playbook (`tune-agx-architect.yml`)

This playbook deploys the production `llama-server.service` unit file to `/etc/systemd/system/llama-server.service`. The unit is described as "llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)" and starts after `network.target`. It also re-applies MAXN power mode and locked clocks before deploying the unit.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

### Drift & Reachability

The node is currently **unregistered** (`registered: false`) and **unreachable** at discovery time. All detected roles and services are empty in the latest `profile_infra.yaml` snapshot, meaning the node is either powered off or has a network issue. The defined intent (three services, two roles) remains the authoritative target state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ARM64 / aarch64** | A 64-bit processor architecture used in mobile devices, embedded systems, and servers like the Jetson. Different from x86_64 used in typical desktops. |
| **CUDA** | NVIDIA's parallel computing platform and API. Allows GPU-accelerated general-purpose computation, essential for running LLM inference on the Jetson's GPU. |
| **DDGUF** | A file format for storing large language model weights, designed for use with llama.cpp. Supports memory-mapping and quantization. |
| **Drift** | The difference between *defined* intent (what should be running) and *detected* reality (what discovery actually found). "Drift: present" means the node doesn't match its declared state. |
| **GGUF** | See DDGUF above — the standard model file format for llama.cpp inference. |
| **LD_LIBRARY_PATH** | An environment variable telling the Linux dynamic linker where to find shared libraries (.so files). Set here to include CUDA libraries. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and reason about language. |
| **MAXN** | NVIDIA Jetson's maximum performance power mode (mode 0). Unlocks all CPU/GPU cores at full clock speed. |
| **nGPU** | NVIDIA GPU — the graphics/accelerator hardware on the Jetson SoC. |
| **nmcli** | Command-line tool for controlling NetworkManager on Linux. Used here to configure the Ethernet connection. |
| **nvpmodel** | NVIDIA Jetson utility for setting the power/performance mode of the SoC. |
| **Oneshot** | A systemd service type that runs a single command and exits (as opposed to a long-running daemon). |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:04 PM EST.*
