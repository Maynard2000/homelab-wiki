# Tailscale Router Hardening

## Overview

This page documents two Ansible-driven deployments that keep the homelab's network reachable over the Tailscale mesh VPN and provide a fast local LLM for triage and routing decisions. The first hardens Tailscale subnet routing on the Pi-hole node; the second deploys a lightweight Qwen2.5-3B-Instruct model on the Orin Nano edge node for real-time intent classification.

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
- Fetches the archive to the Ansible control plane so it can be shipped to the target node.

**Phase 2 — Deploy on `orin-nano`:**
- Creates `/opt/llama.cpp/build` and `/opt/models` directories (owned by `maynard`).
- Unarchives the precompiled ARM64 binaries into `/opt/llama.cpp/build/`.
- Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/`.
- Installs a systemd unit `raphael-router.service` that launches `llama-server` with:
  - Model: `Qwen2.5-3B-Instruct-Q4_K_M.gguf`
  - Context window: 8192 tokens
  - GPU offload: all 99 layers (`--n-gpu-layers 99`)
  - Listening on `0.0.0.0:8085`
- Enables and starts the service immediately.

---

## 2. What Each Service Does in Plain English

| Service | Host | Role |
|---------|------|------|
| `tailscaled` (hardened) | `pihole` (`192.168.1.2`) | Advertises LAN subnet to mesh |
| `raphael-router.service` | `orin-nano` | Fast LLM triage & intent routing |

**Tailscale Subnet Router (Pi-hole):** Without this hardening, the Pi-hole node would only be reachable via its own Tailscale IP. By advertising `192.168.1.0/24`, any device on the Tailscale tailnet can reach *every* machine on the physical LAN through the Pi-hole as a gateway. The `--accept-dns=false` flag is critical—Pi-hole is the DNS authority, and Tailscale must not hijack DNS resolution.

**Tier-0 Router LLM (Orin Nano):** This is the fastest inference endpoint in the homelab. It runs a 3-billion-parameter quantized model that classifies incoming requests (intent routing, urgency triage, tool selection) before heavier models are invoked. The Q4_K_M quantization keeps the model small enough for the Orin Nano's GPU memory while maintaining classification accuracy. Port 8085 exposes an OpenAI-compatible API for the orchestrator to query.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

```
Ansible Control Plane
  ├── harden-tailscale-router.yml → pihole (192.168.1.2)
  └── deploy_tier0_router.yml
        ├── Phase 1: agx-orin → archive & fetch binaries
        └── Phase 2: orin-nano → unarchive, download model, start service
```

### Key Ports & Endpoints

- **Port 8085** on `orin-nano` — `llama-server` HTTP API (OpenAI-compatible `/v1/chat/completions`)
- **Port 41641** on `pihole` — Tailscale's default UDP port for WireGuard tunnel traffic
- **Port 53** on `pihole` — DNS (preserved by `--accept-dns=false`)

### Systemd Units

| Unit | Path | Trigger |
|------|------|---------|
| `tailscaled.service.d/advertise-routes.conf` | `/etc/systemd/system/tailscaled.service.d/` | Drop-in on existing unit |
| `raphael-router.service` | `/etc/systemd/system/raphael-router.service` | Full unit, `Restart=always` |

### Health Monitoring

The `cluster_health.py` tool in the lab-runner actively monitors the Pi-hole node. If it detects `tailscale: unhealthy` in the health output, it fires a push notification:

> *"pihole subnet route 192.168.1.0/24 dropped or tailscaled unhealthy"*

This ensures silent route failures are caught immediately rather than discovered during a remote access attempt.

### Data Flow Summary

1. Remote device connects via Tailscale → reaches Pi-hole's Tailscale IP
2. Pi-hole routes packet to LAN target (e.g., `orin-nano`) using forwarded IP
3. Orchestrator queries `orin-nano:8085` for fast intent classification
4. Based on classification, request is routed to appropriate heavier model or tool

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **LLM** | Large Language Model | The Qwen2.5-3B model on Orin Nano performs fast triage before heavier models |
| **GGUF** | GPT-Generated Unified Format | Quantized model file format used by llama.cpp for efficient local inference |
| **Q4_K_M** | 4-bit K-quant Medium | Quantization level balancing model size vs. quality for edge deployment |
| **IaC** | Infrastructure as Code | Both deployments are declarative Ansible playbooks, version-controlled in Git |
| **DNS** | Domain Name System | Pi-hole's DNS role is protected by `--accept-dns=false` |
| **VPN** | Virtual Private Network | Tailscale provides encrypted mesh connectivity across the tailnet |
| **sysctl** | System Control | Kernel parameter tuning; IP forwarding must be enabled for routing |
| **systemd** | System Daemon Manager | Manages service lifecycle; drop-ins allow non-destructive config overrides |
| **API** | Application Programming Interface | `llama-server` exposes an HTTP API on port 8085 |
| **SM87** | Streaming Multiprocessor 8.7 | NVIDIA GPU architecture target for ARM64 CUDA compilation on Orin |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's parallel computing platform;

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:20 PM EST.*
