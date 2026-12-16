# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65,536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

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

### Services & Ports

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| qdrant | 6333 | `qdrant.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance runs **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter Mixture-of-Experts model quantised to IQ4_XS format across two GGUF shards. Key inference parameters from the tuning playbook:

- **Context size:** 65,536 tokens
- **Bind address:** `0.0.0.0:8080` (all interfaces)
- **Binary path:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/`
- **Service user:** `maynard`

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic throttling.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) and re-applied idempotently by the `tune-agx-architect.yml` playbook before deploying the inference unit.

### CUDA Environment

CUDA paths are configured system-wide via `/etc/profile.d/cuda.sh`:

```
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

This ensures all users and systemd services inherit the correct CUDA binary and library paths without per-unit environment overrides.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | Inference tuning, llama-server unit deploy |

**`setup-agx-orin.yml`** performs initial provisioning:

- Configures passwordless sudo for the `maynard` user (`/etc/sudoers.d/maynard`).
- Sets up **Wired connection 1** on interface `eno1` via `nmcli` with DHCP (auto), designed to pair with a **Pi-hole DHCP reservation** for a stable IP.
- Updates apt cache and applies safe upgrades.
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
- Deploys CUDA profile script and sets MAXN power mode.
- Creates and enables `jetson-clocks.service` for boot-time clock locking.
- Ensures Docker is started and enabled.

**`tune-agx-architect.yml`** handles inference-specific configuration:

- Re-applies `nvpmodel -m 0` and `jetson_clocks` (idempotent).
- Deploys the `llama-server.service` systemd unit with the Architect-role model path, context size, and bind settings.

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (`multi-user.target`) |
| `llama-server.service` | long-running | Boot (`network.target`) |
| `qdrant.service` | long-running | Boot |
| `raphael-rag.service` | long-running | Boot |

### Network & Connectivity

The node connects via Ethernet on `eno1` using DHCP. A Pi-hole DHCP reservation ensures a consistent IP address for homelab service discovery. SSH access uses the standard port configured in inventory. The `llama-server` binds to `0.0.0.0:8080`, making the inference API reachable from any node on the local network.

### Drift & Reconciliation

Currently `registered: false` and `detected: unreachable` — the node is offline or not responding to discovery probes. The `defined` state in `profile_infra.yaml` remains the source of truth. Once the node comes back online, a discovery run should populate `detected` roles and services, and drift should resolve to `none` if the live state matches intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules |
| **ARM64 / aarch64** | A 64-bit processor architecture used in mobile, embedded, and server chips |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **Drift** | A mismatch between the *defined* (intended) configuration and the *detected* (actual) state of a node |
| **GGUF** | A file format for storing large language models optimised for use with llama.cpp |
| **IQ4_XS** | An extreme quantisation scheme (4-bit, extra-small) that compresses model weights to save memory |
| **MAXN** | Maximum Performance — the highest Jetson power mode, unlocking all CPU/GPU clocks |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:40 AM EST.*
