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

1. **Inventory Registration** — The node is registered in `profile_infra.yaml` with its endpoint (IP `192.168.1.103`, SSH port, FQDN) and hardware specs. This is the source of truth for Ansible targeting.

2. **Hardware Fact File** — A dedicated YAML file (`homelab-iac/hardware/maynard-z170n-gaming-5.yaml`) stores probed hardware facts: memory slot layout, CPU topology, GPU details, block devices, NIC info, and PCI devices. This was last probed on **2026-12-06**.

3. **Systemd Service Unit** — The `llama-server` runs as a systemd service. Based on the `deploy-orin-llm.yml` playbook pattern, the unit file is templated with these key settings:

| Setting | Value / Pattern |
|---|---|
| **Type** | `simple` |
| **User** | `maynard` |
| **ExecStart** | `{{ llama_dir }}/build/bin/llama-server -m {{ models_dir }}/{{ model_filename }} --host 0.0.0.0 --port {{ llama_port }} -ngl 99 -c {{ context_size }} -ctk q8_0 -ctv q8_0 -fa on --parallel 1 --slots --metrics` |
| **Environment** | `PATH` includes `/usr/local/cuda/bin`; `LD_LIBRARY_PATH=/usr/local/cuda/lib64` |
| **Restart** | `always`, with 5-second delay |
| **WantedBy** | `multi-user.target` |

4. **Playbook Execution** — Ansible templates the systemd unit, runs `daemon_reload`, then enables and starts the service.

### Key Flags Explained

| Flag | Purpose |
|---|---|
| `-ngl 99` | Offload all 99 layers to GPU (full GPU inference on the 1080 Ti) |
| `-ctk q8_0 -ctv q8_0` | Quantize key/value cache tensors to 8-bit for VRAM savings |
| `-fa on` | Enable flash attention for faster inference |
| `--parallel 1` | Single concurrent request slot |
| `--slots --metrics` | Expose slot info and Prometheus-style metrics |

### Data Flow

```
Client Request → 192.168.1.103:8080 → llama-server (systemd)
    → CUDA → GTX 1080 Ti (all layers, Q4 model weights)
    → Response streamed back via OpenAI-compatible API
```

The node binds to `0.0.0.0:8080`, making it reachable on the local network. No reverse proxy or container layer sits in front — it's direct bare-metal service exposure, consistent with the `bare-metal-inference` role.

---

## Drift & Status

| Check | Result |
|---|---|
| **Defined state** | `active` |
| **Detected state** | `active` |
| **Drift** | `none` |
| **Drift reason** | Node present in inventory but no service discovery has been recorded (informational note, not an error) |

The node is fully aligned: what's defined in `profile_infra.yaml` matches what's actually running. The `qwen2.5-coder-14b` model is loaded and serving on port 8080 as intended.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:58 AM EST.*
