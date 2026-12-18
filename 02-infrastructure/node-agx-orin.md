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

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter Mixture-of-Experts model quantized to UD-IQ4_XS, split across two GGUF shards. The server binds to `0.0.0.0:8080` with a **65,536-token context window**, optimized for deep multi-step reasoning rather than fast code completion.

### Power & Performance Tuning

The node runs at maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum performance, all CPU/GPU cores active).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot unit, `After=multi-user.target`, `RemainAfterExit=yes`).

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | `eno1` via NM "Wired connection 1", DHCP |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` oneshot at boot |
| Docker | Started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook deploys the `llama-server` systemd unit for the Architect role:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080`
- **Context size:** 65,536 tokens
- **Service user:** `maynard`
- **Unit file:** `/etc/systemd/system/llama-server.service`

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` to ensure clocks remain locked after any reboot or config change.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference API (OpenAI-compatible) |
| 8002 | raphael-rag | RAG retrieval API |
| 6333 | qdrant | Vector database |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `After=network.target` |
| `qdrant.service` | long-running | enabled at boot |
| `raphael-rag.service` | long-running | enabled at boot |
| `jetson-clocks.service` | oneshot | `After=multi-user.target` |

### Drift & Recovery

Since `profile_infra.yaml` reports the node as **unreachable** (`detected: []` for roles and services), any re-provisioning should begin with connectivity verification (SSH on the configured port), followed by re-running `setup-agx-orin.yml` if the OS was reinstalled, or `tune-agx-architect.yml` if only the inference stack needs redeployment.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules (Advanced GPU eXperience). |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **GGUF** | A binary file format for storing quantized model weights, used by llama.cpp. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **LD_LIBRARY_PATH** | An environment variable telling the Linux dynamic linker where to find shared libraries. |
| **MAXN** | NVIDIA Jetson's maximum-performance power mode (mode 0), enabling all CPU/GPU cores at full clock. |
| **MoE** | Mixture-of-Experts — a model architecture that activates only a subset of parameters per token, reducing compute cost. |
| **NMCLI** | Command-line tool for controlling NetworkManager (network connections on Linux). |
| **nvgmodel** | NVIDIA's command-line utility to set power modes on Jetson devices. |
| **nvg

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:18 AM EST.*
