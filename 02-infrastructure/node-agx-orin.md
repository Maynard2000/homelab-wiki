# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

| Service | Port | Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector DB for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference |

A future **vision-model** service is planned (on-demand, port TBD).

### LLM Inference Stack

The `llama-server` runs the **Qwen4-35B-A3B** model in `UD-IQ4_XS` quantization (split across two GGUF shards). Key parameters from the tuning playbook:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080`
- **Context size:** 65 536 tokens
- **Service user:** `maynard`

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

1. Sets `nvpmodel -m 0` (MAXN power mode)
2. Runs `jetson_clocks` to lock CPU/GPU clocks at maximum frequency

A dedicated `jetson-clocks.service` systemd unit ensures clock locking persists across reboots (oneshot, `RemainAfterExit=yes`, `WantedBy=multi-user.target`).

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via NetworkManager for Pi-hole DHCP reservation
- CUDA environment variables exported in `/etc/profile.d/cuda.sh`
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Docker service enabled and started
- Safe apt upgrades applied

---

## Deployment & Wiring

### Network & Ports

| Endpoint | Port | Protocol |
|---|---|---|
| SSH | 22 (default) | TCP |
| llama-server | 8080 | HTTP |
| raphael-rag | 8002 | HTTP |
| qdrant | 6333 | HTTP/gRPC |

The node uses a DHCP reservation via Pi-hole on its `eno1` interface (Wired connection 1).

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | system boot |
| `raphael-rag.service` | long-running | system boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

### Ansible Playbooks

| Playbook | Repo | Purpose |
|---|---|---|
| `setup-agx-orin.yml` | lab-runner | Baseline provisioning |
| `tune-agx-architect.yml` | lab-runner | Power + llama-server tuning |

Both playbooks target `hosts: agx-orin` with `become: true`.

### Current State

The node is **unreachable** at discovery time (`detected: unreachable`). All defined services and roles remain the authoritative intent. Once connectivity is restored, discovery should re-populate detected roles and confirm service health.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an LLM's context to ground its answers in factual data. |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp to store quantized model weights. |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit Extra-Small) that compresses model weights to ~4 bits per parameter, reducing memory usage at a minor quality cost. |
| **nvpmodel** | NVIDIA's power-model CLI tool for Jetson devices; mode 0 = MAXN (maximum performance). |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks at their maximum supported frequencies for consistent peak performance. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single die. |
| **aarch64** | 64-bit ARM architecture (also called ARMv8-A / ARM64). |
| **Drift** | The difference between defined intent (what should be running) and detected reality (what is actually running). |
| **oneshot** | A systemd service type for tasks that run once and exit (e.g., applying clock locks at boot). |
| **DHCP reservation** | A fixed IP address assigned to a device's MAC address by the DHCP server, ensuring consistent addressing. |
| **nmcli** | NetworkManager command-line interface for managing network connections on Linux. |
| **Tier-2 deep strategist** | The homelab's role designation for the node handling complex, multi-step reasoning tasks with a large model. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:05 AM EST.*
