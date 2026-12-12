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
- Creates `/opt/llama.cpp/build` and `/opt/models` directories (owned by `maynard`).
- Unarchives the precompiled ARM64 SM87 binaries into `/opt/llama.cpp/build/`.
- Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/`.
- Installs a systemd unit `raphael-router.service` that launches `llama-server` with:
  - Model: `Qwen2.5-3B-Instruct-Q4_K_M.gguf`
  - Context size: 8192 tokens
  - GPU offload: all 99 layers (`--n-gpu-layers 99`)
  - Listening on `0.0.0.0:8085`
  - `LD_LIBRARY_PATH` includes CUDA libs at `/usr/local/cuda/lib64`
- Enables and starts the service immediately.

---

## 2. What Each Service Does (Plain English)

| Node | Service | Purpose |
|------|---------|---------|
| `pihole` (`192.168.1.2`) | `tailscaled` (hardened) | Advertises LAN subnet over Tailscale mesh VPN |
| `orin-nano` | `raphael-router.service` | Fast local LLM for triage & routing decisions |

**Tailscale Subnet Routing (Pi-hole):** Without this, devices on the LAN are only reachable if they individually run Tailscale. By advertising `192.168.1.0/24`, any Tailscale client anywhere in the world can reach every device on the local network through the Pi-hole node acting as a subnet router. IP forwarding is the kernel-level enabler that lets packets hop between the Tailscale tunnel and physical LAN interfaces.

**Tier-0 Router LLM (Orin Nano):** This is the "fast brain" used for quick classification tasks—deciding which downstream service or model should handle an incoming request. Qwen2.5-3B-Instruct is small enough to run entirely in GPU memory on the Orin Nano's integrated GPU, delivering sub-second inference for routing triage without calling a larger, slower model.

---

## 3. How It's Wired Together

### Ports & Endpoints

| Service | Port | Protocol |
|---------|------|----------|
| `llama-server` (orin-nano) | 8085 | HTTP (OpenAI-compatible API) |
| `tailscaled` (pihole) | 41641 (default) | UDP (WireGuard tunnel) |

### Data Flow

1. **Remote access path:** External Tailscale client → Tailscale coordination server → WireGuard tunnel → `pihole` subnet router → LAN device (any `192.168.1.x` host).
2. **Router LLM path:** Upstream orchestrator (e.g., `cluster_health.py` or harness) → HTTP POST to `orin-nano:8085` → Qwen2.5-3B classifies intent → response routes to appropriate downstream service.

### Systemd Units

- **`tailscaled.service.d/advertise-routes.conf`** — drop-in on `pihole`; ensures route advertisement survives reboots and service restarts.
- **`raphael-router.service`** — full unit on `orin-nano`; `Restart=always` with 5-second backoff ensures the LLM endpoint self-heals after crashes.

### Health Monitoring

The `cluster_health.py` tool periodically checks all nodes. If `pihole` reports `tailscale: unhealthy`, it fires a push notification alerting that the subnet route `192.168.1.0/24` has dropped or `tailscaled` is unresponsive—critical for maintaining remote access.

### Deployment Method

Both deployments are declarative Ansible playbooks stored in `~/homelab-iac` and committed to Git before execution (Infrastructure as Code). Running the playbook is idempotent—re-running it only makes changes if the current state drifts from the desired configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **LLM** | Large Language Model | The Tier-0 router uses a small LLM (Qwen2.5-3B) for fast triage decisions |
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp for efficient CPU/GPU inference |
| **IaC** | Infrastructure as Code | Both deployments are declarative Ansible playbooks version-controlled in Git |
| **VPN** | Virtual Private Network | Tailscale creates an encrypted mesh VPN connecting all homelab nodes |
| **DNS** | Domain Name System | Pi-hole handles DNS; `--accept-dns=false` prevents Tailscale from hijacking it |
| **SM87** | Streaming Multiprocessor 8.7 (CUDA compute capability) | The ARM64 GPU architecture on the Orin Nano; binaries are compiled specifically for this |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU programming platform; `LD_LIBRARY_PATH` points to CUDA libs for GPU offload |
| **Q4_K_M** | 4-bit K-quantized Medium | Quantization scheme that reduces model size ~4× with minimal quality loss, fitting in GPU memory |
| **sysctl** | System Control | Linux kernel parameter interface; used to enable IP forwarding persistently |
| **systemd** | System Daemon (Linux init system) | Manages service lifecycle; drop-ins and units ensure services start correctly on boot |
| **API** | Application Programming Interface | `llama-server` exposes an OpenAI-compatible HTTP

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:49 AM EST.*
