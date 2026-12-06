# Node Deep-Dive: maynard-Z170N-Gaming-5

## Overview

**maynard-Z170N-Gaming-5** is a bare-metal x86_64 inference node in the homelab, serving as a **tier-1-fast-tactician** and **bare-metal-inference** worker. It runs a single primary service — `llama-server` — hosting the **qwen2.5-coder-14b** model on port **8080**. The node is registered, active, and shows no drift between defined intent and detected reality.

---

## Hardware Specifications

| Component | Detail |
|---|---|
| **Board** | Gigabyte Z170N-Gaming 5 (mini-ITX) |
| **BIOS** | F5 (2016-04-25) |
| **CPU** | Intel Core i7-6700K @ 4.00 GHz (4C/8T, max 4.2 GHz) |
| **RAM** | 16 GB DDR4-2133 (2× 8 GB G.Skill F4-3200C16-8GTZ in dual-channel; 2 slots free, max 64 GB) |
| **GPU** | NVIDIA GeForce GTX 1080 Ti — 11,264 MiB VRAM, 1987 MHz core, driver 580.196.07 |
| **Storage** | Samsung 970 EVO Plus 2 TB NVMe (boot/OS); 3× Hitachi HUA723020ALA641 1.8 TB HDDs (rotational); 1× OCZ-Vector 180 112 GB SSD |
| **Networking** | Qualcomm Atheros Killer E2400 GbE (`enp9s0`, up at 1000 Mb/s); Intel Wireless 8260 (`wlp10s0`, up) |
| **IP Address** | 192.168.1.103 |
| **Architecture** | x86_64 |

The GTX 1080 Ti's 11 GB of VRAM is the key constraint and enabler here — it's what makes this node a viable inference target for a 14B-parameter model at Q4 quantization.

---

## Roles

| Role | Status | Meaning |
|---|---|---|
| `tier-1-fast-tactician` | Defined & Detected | Fast-response inference node for latency-sensitive tasks |
| `bare-metal-inference` | Defined & Detected | Runs inference directly on hardware (no containerization) |
| `code-scout` | Future (planned) | Planned role for code-focused scouting/analysis tasks |

---

## Services

### llama-server (Primary & Only Active Service)

| Property | Value |
|---|---|
| **Service Name** | `llama-server` |
| **Port** | 8080 |
| **State** | Enabled, running |
| **Loaded Model** | `qwen2.5-coder-14b` |
| **Drift** | None — defined intent matches detected reality |

This is a `llama.cpp`-based server that exposes an OpenAI-compatible API on port 8080. It serves the **Qwen 2.5 Coder 14B** model, which is a code-specialized language model well-suited for the node's planned `code-scout` role.

---

## Deployment & Wiring

### How It's Deployed

The node is managed through the `homelab-iac` repository using Ansible playbooks. Based on the playbook patterns visible in the repo (e.g., `deploy-orin-llm.yml`), the deployment follows this structure:

1. **Inventory Registration** — The node is registered in `profile_infra.yaml` with its endpoint address (`192.168.1.103`), SSH port, and FQDN resolved via inventory variables. Hardware specs, roles, and service definitions are declared here as the authoritative source of intent.

2. **Systemd Unit** — The `llama-server` runs as a systemd service (`Type=simple`). Based on the `deploy-orin-llm.yml` playbook pattern, the unit is configured with:
   - **User/Group:** `maynard`
   - **Working Directory:** `{{ llama_dir }}`
   - **Environment:** CUDA paths set via `PATH` and `LD_LIBRARY_PATH` pointing to `/usr/local/cuda`
   - **ExecStart:** `{{ llama_dir }}/build/bin/llama-server` with flags:
     - `-m {{ models_dir }}/{{ model_filename }}` — the GGUF model file
     - `--host 0.0.0.0` — listen on all interfaces
     - `--port {{ llama_port }}` — port 8080
     - `-ngl 99` — offload all layers to GPU (the 1080 Ti handles this)
     - `-c {{ context_size }}` — context window size
     - `-ctk q8_0 -ctv q8_0` — quantized key/value cache tensors
     - `-fa on` — flash attention enabled
     - `--parallel 1 --slots --metrics` — single-slot with metrics endpoint
   - **Restart Policy:** `Restart=always`, `RestartSec=5` — auto-restarts on crash after 5 seconds

3. **Playbook Execution** — Ansible pushes the systemd unit file, reloads the systemd daemon (`daemon_reload: true`), then enables and starts the service. The unit is set to `WantedBy=multi-user.target` so it starts on boot.

### Data Flow

```
Client Request → 192.168.1.103:8080 → llama-server (systemd)
    → GPU inference on GTX 1080 Ti (all layers offloaded, -ngl 99)
    → Model: qwen2.5-coder-14b (GGUF, Q4 quantization)
    → Response streamed back to client
```

The node sits on the `192.168.1.0/24` LAN with a 1 Gb/s wired connection via the Killer E2400 NIC. The `bare-metal-inference` role means no Docker or container runtime is involved — the service runs directly on the host OS under systemd.

### Drift Status

The `profile_infra.yaml` records **drift: none** for this node. The defined service (llama-server on the inventory-resolved port, state enabled) matches the detected reality (llama-server running on port 8080, model `qwen2.5-coder-14b`). The drift reason field notes the node is present in inventory with no service discovery anomalies.

---

## Key Takeaways

- **Single-purpose node:** One GPU, one model, one port. Simple and reliable.
- **GPU-bound inference:** The `-ngl 99` flag means all model layers run on the 1080 Ti's CUDA cores. The 11 GB VRAM fits the 14B Q4 model comfortably.
- **Bare-metal, no containers:** Direct systemd management keeps overhead minimal and avoids container runtime complexity.
- **Future-ready:** The `code-scout` role is planned but not yet active — the current `qwen2.5-coder-14b` model is already code-focused, so this role may simply formalize existing usage.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:20 UTC.*
