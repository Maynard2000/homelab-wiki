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

1. **Inventory Registration** — The node is declared in `profile_infra.yaml` with `registered: true`, its IP (`192.168.1.103`), and hardware specs. The hardware YAML (`maynard-z170n-gaming-5.yaml`) stores probed facts (last probed 2026-12-06).

2. **Systemd Unit** — A systemd service unit is templated via Ansible. Based on the `deploy-orin-llm.yml` playbook pattern, the unit file for maynard's `llama-server` would follow this structure:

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
| `--host 0.0.0.0` | Binds to all interfaces so other homelab nodes can reach it |
| `--port 8080` | Standard inference API port |
| `-ngl 99` | Offloads all layers to GPU (GTX 1080 Ti) |
| `-c {{ context_size }}` | Sets context window length |
| `-ctk q8_0 -ctv q8_0` | Quantizes key/value cache to 8-bit for VRAM savings |
| `-fa on` | Enables flash attention for faster inference |
| `--parallel 1` | Single concurrent request slot |
| `--slots --metrics` | Exposes slot and metrics endpoints for monitoring |
| `Restart=always` | Auto-restarts on crash |

4. **CUDA Environment** — The unit sets `LD_LIBRARY_PATH` to `/usr/local/cuda/lib64` and prepends CUDA binaries to `PATH`, ensuring the `llama-server` binary links against the correct NVIDIA driver stack (580.196.07).

### Data Flow

```
Client Request → 192.168.1.103:8080 → llama-server (systemd)
    → GPU inference on GTX 1080 Ti (all layers, -ngl 99)
    → Response streamed back via OpenAI-compatible API
```

The node runs bare-metal (no Docker), so there's no container networking overhead. The service listens directly on the host's network stack via `enp9s0` at 1 Gb/s.

### Drift Monitoring

The `profile_infra.yaml` tracks three states per node:

- **Defined** — What the operator intends (llama-server on port 8080, enabled)
- **Detected** — What's actually running (llama-server on port 8080, serving qwen2.5-coder-14b)
- **Future** — Planned additions (code-scout role, no services yet)

Current drift status is **none** — the detected state matches defined intent perfectly.

---

## Summary

maynard-Z170N-Gaming-5 is a focused, single-purpose inference node. Its GTX 1080 Ti with 11 GB VRAM handles the full qwen2.5-coder-14b model at Q4 quantization with KV-cache compression, serving code-focused completions on port 8080. Deployment is straightforward: one Ansible-managed systemd unit, one model file, one GPU. The node's `code-scout` future role suggests it will continue serving as the homelab's dedicated code-analysis endpoint.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:33 UTC.*
