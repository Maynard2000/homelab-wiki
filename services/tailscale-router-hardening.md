# Tailscale Router Hardening

## Overview

This page documents two Ansible-driven deployments that keep the homelab's network reachable over the Tailscale mesh VPN and provide a fast local LLM for triage and routing decisions. The first hardens Tailscale subnet routing on the Pi-hole node; the second deploys a lightweight Qwen2.5-3B-Instruct model on the Orin Nano edge node.

---

## 1. What Is Installed & Configured

### Tailscale Subnet Routing — Pi-hole (`pihole` `192.168.1.2`)

The playbook `harden-tailscale-router.yml` targets the Pi-hole node and performs three critical tasks:

- **Kernel IP forwarding** — persists `net.ipv4.ip_forward` and `net.ipv6.conf.all.forwarding` set to `1` via `/etc/sysctl.d/99-tailscale.conf`. This allows the Pi-hole box to route packets between the Tailscale interface and the LAN.
- **Systemd drop-in for route advertisement** — creates `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` which appends an `ExecStartPost` command:

```
/usr/bin/tailscale up --advertise-routes=192.168.1.0/24 --accept-dns=false
```

This guarantees that every time `tailscaled` starts, it re-advertises the full `192.168.1.0/24` subnet to the Tailscale coordination server. The `--accept-dns=false` flag prevents Tailscale from overriding Pi-hole's DNS role.

A handler (`Reload systemd`) fires whenever the drop-in file changes, ensuring `systemctl daemon-reload` runs so the new unit configuration takes effect immediately.

### Tier-0 Router LLM — Orin Nano (`orin-nano`)

The playbook `deploy_tier0_router.yml` is a two-phase deployment:

**Phase 1 — Package binaries from `agx-orin`:**
- Archives `/opt/llama.cpp/build/bin` (precompiled ARM64 SM87 `llama-server` binaries) into `/tmp/llama-bin-orin.tar.gz`.
- Fetches the archive to the Ansible control plane for transfer to the target node.

**Phase 2 — Deploy on `orin-nano`:**
- Creates directories `/opt/llama.cpp/build` and `/opt/models` (owned by user `maynard`).
- Unarchives the precompiled ARM64 SM87 binaries into `/opt/llama.cpp/build/`.
- Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face (~2 GB) into `/opt/models/`.
- Installs a systemd unit `raphael-router.service` that launches `llama-server` with:
  - Model: `Qwen2.5-3B-Instruct-Q4_K_M.gguf`
  - Context size: 8192 tokens
  - GPU layers: 99 (full offload to CUDA)
  - Listening on `0.0.0.0:8085`
  - `LD_LIBRARY_PATH` includes CUDA libs at `/usr/local/cuda/lib64`
- Enables and starts the service immediately.

---

## 2. What Each Service Does in Plain English

| Node | Service | Purpose |
|------|---------|---------|
| `pihole` (`192.168.1.2`) | `tailscaled` (hardened) | Advertises LAN subnet over mesh VPN |
| `orin-nano` | `raphael-router.service` | Fast local LLM for triage/routing |

**Tailscale Subnet Router (Pi-hole):** Without this, devices on the LAN are only reachable if Tailscale is running on each one individually. By advertising `192.168.1.0/24`, any Tailscale client anywhere in the world can reach every device on the home LAN through the Pi-hole as a gateway—no per-device agent required.

**Tier-0 Router LLM (Orin Nano):** This is the "fast brain" for Raphael's triage pipeline. When a task arrives, the 3B-parameter Qwen model classifies intent and routes to the appropriate handler in under a second. It's intentionally small and fast—depth comes from larger models downstream. The Q4_K_M quantization keeps it within the Orin Nano's memory budget while maintaining instruction-following quality.

---

## 3. How It's Wired Together Under the Hood

### Ports & Endpoints

| Service | Port | Protocol |
|---------|------|----------|
| `llama-server` (orin-nano) | 8085 | HTTP (OpenAI-compat) |
| `tailscaled` (pihole) | 41641 | UDP (WireGuard) |

### Data Flow

1. **Remote access path:** External Tailscale client → Tailscale coordination server → Pi-hole subnet router → LAN device (e.g., SSH to any `192.168.1.x` host).
2. **Triage path:** Incoming task → Raphael harness → `orin-nano:8085` (Qwen2.5-3B classifies) → routes to appropriate tool/agent.

### Systemd Units

- **`tailscaled.service.d/advertise-routes.conf`** — drop-in on Pi-hole; ensures route advertisement survives reboots and service restarts.
- **`raphael-router.service`** — full unit on Orin Nano; `Restart=always` with 5-second backoff ensures the LLM endpoint is self-healing.

### Health Monitoring

The `cluster_health.py` tool in the lab-runner watches for Tailscale health on Pi-hole. If it detects `tailscale: unhealthy`, it fires a push notification:

> "pihole subnet route 192.168.1.0/24 dropped or tailscaled unhealthy"

This closes the loop—hardening is deployed via Ansible, but ongoing health is monitored by the Raphael tooling layer.

### Deployment Method

Both deployments are **Infrastructure as Code** managed through Ansible playbooks in `~/homelab-iac`. They are idempotent—re-running the playbook on an already-configured node produces no changes. All state is committed to Git before execution, providing a full audit trail.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **LLM** | Large Language Model | The Qwen2.5-3B model powering fast triage decisions |
| **GGUF** | GPT-Generated Unified Format | Quantized model file format used by llama.cpp |
| **Q4_K_M** | 4-bit K-quant Medium | Quantization level balancing size vs. quality |
| **IaC** | Infrastructure as Code | Both deployments are declarative Ansible playbooks |
| **SM87** | Streaming Multiprocessor 8.7 | NVIDIA GPU architecture on Orin Nano (CUDA compute capability) |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; LLM runs fully on GPU |
| **DNS** | Domain Name System | Pi-hole's role; `--accept-dns=false` preserves it |
| **VPN** | Virtual Private Network | Tailscale provides encrypted mesh connectivity |
| **sysctl** | System Control | Kernel parameter tuning for IP forwarding |
| **systemd** | System Daemon Manager | Manages service lifecycle on both nodes |
| **TTL** | Time To Live | Relevant to routing—stale routes cause unreachable hosts |
| **OOM** | Out Of Memory | Risk if model is too large; Q4_K_M keeps within budget |
| **KV-cache** | Key-Value Cache | GPU memory used for context; 8192 ctx-size impacts VRAM |

**Why this matters:** The subnet router ensures you never lose access to your homelab, even when away. The Tier-0 LLM ensures Raphael can triage tasks in <

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:59 AM EST.*
