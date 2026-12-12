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
- Fetches the archive to the Ansible control plane.

**Phase 2 — Deploy on `orin-nano`:**
- Creates `/opt/llama.cpp/build` and `/opt/models` directories (owned by `maynard`).
- Unarchives the precompiled ARM64 SM87 binaries into `/opt/llama.cpp/build/`.
- Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/`.
- Installs a systemd unit `raphael-router.service` that launches `llama-server` with:
  - Model: `Qwen2.5-3B-Instruct-Q4_K_M.gguf`
  - Context size: **8192 tokens**
  - GPU offload: `--n-gpu-layers 99` (all layers to GPU)
  - Listening on `0.0.0.0:8085`
  - `LD_LIBRARY_PATH` includes CUDA libs at `/usr/local/cuda/lib64`
- Enables and starts the service immediately.

---

## 2. What Each Service Does in Plain English

| Component | Host | Purpose |
|-----------|------|---------|
| `tailscaled` (subnet router) | `pihole` (`192.168.1.2`) | Advertises LAN to mesh VPN |
| `raphael-router.service` | `orin-nano` | Fast LLM triage & routing |

**Tailscale Subnet Routing** turns the Pi-hole box into a gateway. Any device on the Tailscale network can reach `192.168.1.0/24` resources (Pi-hole itself, other LAN devices) without needing individual Tailscale installs on each LAN device. The `--accept-dns=false` flag is critical: Pi-hole is the authoritative DNS server, and Tailscale must not hijack DNS resolution.

**Tier-0 Router LLM** provides a low-latency, locally-hosted language model used for quick triage decisions—classifying incoming requests, routing tasks to the appropriate worker, and making lightweight judgments before escalating to larger models. The 3B parameter Qwen2.5 model with Q4_K_M quantization strikes a balance between speed and reasoning quality on edge hardware.

---

## 3. How It Is Deployed & Wired Together

### Ports & Network Flow

| Service | Port | Protocol |
|---------|------|----------|
| `llama-server` (router) | 8085 | HTTP |
| `tailscaled` | 41641 | UDP (WireGuard) |

The router LLM listens on port **8085** across all interfaces, making it accessible to other homelab nodes over both LAN and Tailscale. Tailscale's WireGuard tunnel uses UDP 41641 by default.

### Systemd Units

- **`tailscaled.service.d/advertise-routes.conf`** — A drop-in override on the existing `tailscaled.service`. Uses `ExecStartPost` (not `ExecStart`) so it runs *after* the main daemon starts, issuing the `tailscale up` command with route advertisement flags.
- **`raphael-router.service`** — A standalone unit with `Restart=always` and `RestartSec=5`, ensuring the LLM server auto-recovers from crashes within 5 seconds.

### Data Flow

1. **Ansible control plane** runs `harden-tailscale-router.yml` → SSHes to `pihole` → writes sysctl + systemd drop-in → reloads systemd.
2. **Ansible control plane** runs `deploy_tier0_router.yml` → archives binaries from `agx-orin` → fetches to control node → SSHes to `orin-nano` → unarchives, downloads model, installs unit, starts service.
3. **Health monitoring** — `cluster_health.py` checks all nodes in parallel (8-thread pool). If `pihole` reports `tailscale: unhealthy`, it fires a Push notification alerting that the subnet route `192.168.1.0/24` has dropped.

### IaC Principles

Both playbooks live in `~/homelab-iac` and are committed to Git before execution. All configuration is declarative—no manual SSH edits. The `lan_subnet` variable (`192.168.1.0/24`) is defined once at the play level, making it easy to audit or change.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | Both deployments are declarative Ansible playbooks in Git—no snowflake servers |
| **LLM** | Large Language Model | The Tier-0 router runs a 3B-parameter LLM for fast triage |
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp |
| **Q4_K_M** | 4-bit K-quant Medium | Quantization scheme reducing model size ~4× with minimal quality loss |
| **SM87** | Streaming Multiprocessor 8.7 | NVIDIA GPU architecture target for the ARM64 CUDA binaries |
| **sysctl** | System Control | Linux kernel parameter interface; used to enable IP forwarding |
| **systemd** | System Daemon | Linux init system; manages service lifecycle and drop-in overrides |
| **ExecStartPost** | — | Systemd directive running a command *after* the main process starts |
| **WireGuard** | — | The VPN protocol Tailscale uses under the hood (UDP-based) |
| **DNS** | Domain Name System | Pi-hole's role; `--accept-dns=false` prevents Tailscale from overriding it |
| **LAN** | Local Area Network | The `192.168.1.0/2

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:14 PM EST.*
