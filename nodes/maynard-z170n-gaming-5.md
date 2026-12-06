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

1. **Inventory Registration** — The node is declared in `profile_infra.yaml` with its endpoint (IP `192.168.1.103`, SSH port, FQDN), hardware specs, roles, and service definitions. The hardware YAML (`maynard-z170n-gaming-5.yaml`) stores probed facts (last probed 2026-12-06).

2. **Systemd Unit** — A systemd service unit is templated and deployed via Ansible. Based on the `deploy-orin-llm.yml` playbook pattern, the unit file looks like:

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

3. **Key Flags Explained:**

| Flag | Purpose |
|---|---|
| `--host 0.0.0.0` | Listen on all interfaces (reachable at 192.168.1.103:8080) |
| `-ngl 99` | Offload all layers to GPU (GTX 1080 Ti) |
| `-c {{ context_size }}` | Set context window size |
| `-ctk q8_0 -ctv q8_0` | Quantize key/value cache to 8-bit for VRAM savings |
| `-fa on` | Enable flash attention for faster inference |
| `--parallel 1` | Single concurrent request slot |
| `--slots --metrics` | Expose slot info and Prometheus-style metrics |
| `Restart=always` | Auto-restart on crash (5-second delay) |

4. **CUDA Dependency** — The service expects CUDA libraries at `/usr/local/cuda/lib64` and the CUDA binary path in `$PATH`. The GTX 1080 Ti (Pascal architecture, compute capability 6.1) is supported by driver 580.196.07.

### Data Flow

```
Client Request → 192.168.1.103:8080 → llama-server (systemd)
    → Model weights loaded from {{ models_dir }}/qwen2.5-coder-14b
    → GPU inference on GTX 1080 Ti (all layers, -ngl 99)
    → Response streamed back via OpenAI-compatible API
```

### Drift Monitoring

The `profile_infra.yaml` tracks three states: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). For maynard-Z170N-Gaming-5, all three align — the node is `active` in both defined and detected states with `drift: none`. The loaded model on port 8080 is confirmed as `qwen2.5-coder-14b`.

---

## Summary

This is a focused, single-purpose inference node. A 2016-era mini-ITX board with a GTX 1080 Ti punches above its weight by running a 14B code model entirely on GPU. The deployment is simple: one systemd unit, one model, one port. The `code-scout` role is planned but not yet active — when it lands, this node will likely serve as the fast-path code analysis endpoint for the homelab's AI workflows.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:46 UTC.*
