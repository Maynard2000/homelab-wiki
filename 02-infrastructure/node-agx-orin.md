# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG pipeline** (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time, so detected roles and services are empty. The defined intent remains authoritative.

---

## Configuration & Components

### Services

Three services are defined and enabled on `agx-orin`:

| Service | Port | Systemd Unit | Purpose |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | LLM inference (Qwen4-35B) |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API backend |
| qdrant | 6333 | `qdrant.service` | Vector database store |

The loaded model on port 8080 is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, a quantized GGUF split across two shards.

### Power & Clock Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at max frequency).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking during inference bursts.

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clocks are re-locked on every boot.

### llama-server Systemd Unit

The Architect-role unit deploys to `/etc/systemd/system/llama-server.service` with these key parameters:

| Parameter | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65 536 tokens |
| Service user | `maynard` |

The unit starts `After=network.target` to ensure network availability before the inference server binds.

---

## Deployment & Wiring

### Baseline Setup Playbook

The `setup-agx-orin.yml` playbook performs initial provisioning:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
2. **Ethernet configuration** — `eno1` interface set to DHCP via NetworkManager (`Wired connection 1`), relying on Pi-hole DHCP reservation for a stable IP.
3. **Package installation** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
4. **CUDA environment** — `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
5. **Power mode** — `nvpmodel -m 0` applied immediately.
6. **Clock lock service** — `jetson-clocks.service` created and enabled.
7. **Docker** — started and enabled.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Playbook Execution Order

1. `setup-agx-orin.yml` — baseline OS, networking, packages, CUDA, power.
2. `tune-agx-architect.yml` — deploy llama-server unit with Architect model config.

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board. |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like ML inference. |
| **nvgpu** | NVIDIA GPU kernel driver module on Tegra/Jetson platforms. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration. |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for quantized LLM weights. |
| **RAG** | Retrieval-Augmented Generation — technique combining LLM generation with external knowledge retrieval from a vector store. |
| **Qdrant** | Open-source vector database used for storing and querying embeddings. |
| **MAXN** | Maximum Power mode on Jetson — unlocks all CPU/GPU cores at peak frequency. |
| **nvpmodel** | NVIDIA power-model CLI tool for selecting Jetson power profiles. |
| **jetson_clocks** | NVIDIA utility that locks hardware clocks to maximum for sustained performance. |
| **systemd** | Init system and service manager on Linux; manages unit files for daemons. |
| **oneshot** | Systemd service type for tasks that run once and exit (not a long-running daemon). |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically on a network. |
| **Pi-hole** | Network-level ad blocker that also acts as a DHCP server with static reservations. |
| **NetworkManager (nmcli)** | CLI tool for configuring network connections on Linux via the NetworkManager daemon. |
| **Drift** | Discrepancy between defined intent (desired state) and detected reality (actual state). |
| **Tier-2 deep strategist** | Role designation for the node handling complex, multi-step reasoning tasks with large models. |
| **Context size** | Maximum number of tokens the model can consider in a single inference pass (here: 65 536). |
| **Quantization (IQ4_XS)** | Reducing

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:33 AM EST.*
