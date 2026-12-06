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

1. **Inventory Registration** — The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key with `registered: true`. Its endpoint details (IP, SSH port, FQDN) are resolved via variable references from `inventory.json`.

2. **Hardware Fact Collection** — A hardware probe (`maynard-z170n-gaming-5.yaml`) captures system specs, memory slots, CPU topology, GPU details, block devices, NICs, and PCI devices. The last probe was recorded at **2026-12-06T09:15:41Z**.

3. **Systemd Unit Deployment** — The `llama-server` binary is deployed as a systemd service. Based on the playbook pattern from `deploy-orin-llm.yml`, the unit file follows this template:

```ini
[Service]
Type=simple
User=maynard
Group=maynard
WorkingDirectory={{ llama_dir }}
Environment="PATH=/usr/local/cuda/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
Environment="LD_LIBRARY_PATH=/usr/local/cuda/lib64"
ExecStart={{ llama_dir }}/build/bin/llama-server \
  -m {{ models_dir }}/{{ model_filename }} \
  --host 0.0.0.0 \
  --port {{ llama_port }} \
  -ngl 99 \
  -c {{ context_size }} \
  -ctk q8_0 \
  -ctv q8_0 \
  -fa on \
  --parallel 1 \
  --slots \
  --metrics
Restart=always
RestartSec=5
```

4. **Service Activation** — After the unit file is written, Ansible reloads the systemd daemon and enables/starts the service.

### Key Deployment Parameters

| Parameter | Value | Purpose |
|---|---|---|
| `--host 0.0.0.0` | Listen on all interfaces | Makes the API reachable from the network |
| `--port 8080` | Port 8080 | Standard inference API port |
| `-ngl 99` | Offload all layers to GPU | Maximum GPU utilization on the 1080 Ti |
| `-ctk q8_0` / `-ctv q8_0` | Quantized KV cache | Reduces VRAM usage for the key-value cache |
| `-fa on` | Flash Attention enabled | Speeds up attention computation |
| `--parallel 1` | Single parallel slot | One request at a time (VRAM-constrained) |
| `--slots` / `--metrics` | Slot tracking & metrics | Observability for request monitoring |
| `Restart=always` | Auto-restart on failure | Resilience — service recovers from crashes |
| `RestartSec=5` | 5-second restart delay | Brief cooldown before restart |

### Data Flow

```
Client Request → 192.168.1.103:8080 → llama-server (systemd)
    → GPU inference (GTX 1080 Ti, all layers offloaded)
    → Response streamed back to client
```

The node runs as user `maynard` with CUDA libraries loaded from `/usr/local/cuda/lib64`. The model file (`qwen2.5-coder-14b`) is stored in the models directory and loaded at service start. With `-ngl 99`, all transformer layers are pushed to GPU VRAM, making the 11 GB GTX 1080 Ti the critical resource.

### Drift Monitoring

The `profile_infra.yaml` tracks three states for this node:

| State | Value |
|---|---|
| **Defined** | `active` — operator intent |
| **Detected** | `active` — machine-observed reality |
| **Future** | `active` — planned state |
| **Drift** | `none` |

The drift reason notes: *"Node present in inventory but no service discovery has been recorded."* This means the node's status is confirmed through its service definition matching, but automated service discovery (e.g., health checks or port scanning) hasn't independently verified it yet. The `loaded_models` field confirms `:8080 -> qwen2.5-coder-14b` is the active model binding.

---

## Summary

maynard-Z170N-Gaming-5 is a focused, single-purpose inference node. It takes a compact mini-ITX build and dedicates its GTX 1080 Ti to serving a code-specialized LLM via a systemd-managed `llama-server` process. The deployment is straightforward: Ansible writes the unit file, systemd manages the lifecycle, and the node exposes a single port (8080) for inference requests. Its planned `code-scout` role aligns naturally with the qwen2.5-coder model already loaded.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:32 UTC.*
