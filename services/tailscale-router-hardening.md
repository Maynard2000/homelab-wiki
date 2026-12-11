# Tailscale Router Hardening

## Overview

This page documents two Ansible-driven deployments that keep the homelab's network reachable over the Tailscale mesh VPN and provide a fast local LLM for triage and routing decisions. The first hardens Tailscale subnet routing on the Pi-hole node; the second deploys a lightweight Qwen2.5-3B-Instruct model on the Orin Nano edge node.

---

## 1. What Is Installed & Configured

### Tailscale Subnet Routing — Pi-hole (`pihole` `192.168.1.2`)

The playbook `harden-tailscale-router.yml` targets the Pi-hole node and performs two critical tasks:

- **Kernel IP forwarding** — persists `net.ipv4.ip_forward` and `net.ipv6.conf.all.forwarding` set to `1` via `/etc/sysctl.d/99-tailscale.conf`. This allows the Pi-hole box to route packets between the Tailscale interface and the LAN.
- **Systemd drop-in for route advertisement** — creates `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` which appends an `ExecStartPost` command:

```
/usr/bin/tailscale up --advertise-routes=192.168.1.0/24 --accept-dns=false
```

This guarantees that every time `tailscaled` starts, it re-advertises the full `192.168.1.0/24` subnet to the Tailscale coordination server. The `--accept-dns=false` flag prevents Tailscale from overriding Pi-hole's DNS role.

### Tier-0 Router LLM — Orin Nano (`orin-nano`)

The playbook `deploy_tier0_router.yml` is a two-phase deployment:

**Phase 1 — Package binaries from `agx-orin`:**
- Archives `/opt/llama.cpp/build/bin` (precompiled ARM64 SM87 `llama-server` binaries) into `/tmp/llama-bin-orin.tar.gz`.
- Fetches the archive to the Ansible control plane.

**Phase 2 — Deploy on `orin-nano`:**
- Creates `/opt/llama.cpp/build` and `/opt/models` directories (owned by `maynard`).
- Unarchives the precompiled ARM64 SM87 binaries into `/opt/llama.cpp/build/`.
- Downloads the **Qwen2.5-3B-Instruct Q4_K_M GGUF** model from Hugging Face into `/opt/models/`.
- Installs and enables `raphael-router.service` — a systemd unit that launches `llama-server` on **port 8085** with `--ctx-size 8192` and `--n-gpu-layers 99` (full GPU offload).

---

## 2. What Each Service Does in Plain English

| Component | Host | Role |
|---|---|---|
| Tailscale subnet router | `pihole` (`192.168.1.2`) | Routes LAN traffic over mesh VPN |
| `raphael-router.service` | `orin-nano` | Fast local LLM for triage & routing |

**Tailscale Subnet Router (Pi-hole):** Without this, devices on the LAN are only reachable if they individually run Tailscale. By advertising `192.168.1.0/24`, the Pi-hole node acts as a gateway — any Tailscale client anywhere in the world can reach any device on the home LAN through the encrypted mesh. IP forwarding is the kernel switch that makes this routing possible.

**Tier-0 Router LLM (Orin Nano):** This is the "fast triage brain." When a request arrives, a small 3B-parameter model running on the Orin Nano's GPU classifies intent and routes it — either to a heavier model or to a tool. Running it locally on ARM64 with full GPU offload (`--n-gpu-layers 99`) keeps latency low. The service auto-restarts on failure (`Restart=always`, 5-second backoff).

---

## 3. How It Is Deployed & Wired Together

### Ports & Endpoints

| Service | Port | Protocol |
|---|---|---|
| `llama-server` (router) | 8085 | HTTP (OpenAI-compatible) |
| `tailscaled` | 41641 | UDP (WireGuard) |

### Data Flow

1. **Remote access path:** External Tailscale client → Tailscale coordination server → `pihole` subnet route → LAN device.
2. **Router LLM path:** Upstream orchestrator → `orin-nano:8085` → classification response → routing decision.

### Systemd Units

- **`tailscaled.service.d/advertise-routes.conf`** — drop-in on Pi-hole; `ExecStartPost` re-advertises the subnet on every daemon start.
- **`raphael-router.service`** — full unit on Orin Nano; runs as user `maynard`, sets `LD_LIBRARY_PATH` to include the llama.cpp build and CUDA libs, binds `0.0.0.0:8085`.

### Ansible Playbook Details

| Playbook | Target | Key Action |
|---|---|---|
| `harden-tailscale-router.yml` | `pihole` | sysctl + systemd drop-in |
| `deploy_tier0_router.yml` | `agx-orin` → `orin-nano` | archive, fetch, deploy |

The `deploy_tier0_router.yml` playbook runs two plays sequentially: first it packages binaries from `agx-orin` (the build machine), then deploys them to `orin-nano`. The model is pulled fresh from Hugging Face on each run (`ansible.builtin.get_url` with a 300-second timeout). Both playbooks use `become: true` where root privileges are needed and notify handlers for systemd reloads.

### Health Monitoring

The `cluster_health.py` tool in the lab-runner checks Tailscale status on `pihole`. If it detects `tailscale: unhealthy`, it fires a Pushover notification alerting that the subnet route `192.168.1.0/24` has dropped or the daemon is unhealthy.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; enables efficient local inference |
| **IaC** | Infrastructure as Code | Both deployments are declarative Ansible playbooks — reproducible, version-controlled |
| **LLM** | Large Language Model | The Qwen2.5-3B model serves as a fast triage classifier |
| **LAN** | Local Area Network | The `192.168.1.0/24` subnet being advertised over Tailscale |
| **SM87** | Streaming Multiprocessor 8.7 | The ARM64 GPU compute capability on the Orin Nano; binaries are compiled for this arch |
| **sysctl** | System Control | Linux kernel parameter interface; used to enable IP forwarding |
| **TLA** | Three-Letter Acronym | (meta) — shorthand used throughout homelab docs |
| **VPN** | Virtual Private Network | Tailscale provides an encrypted mesh VPN connecting all nodes |
| **Q4_K_M** | 4-bit K-quant Medium | Quantization level of the GGUF model — balances quality vs. memory footprint |
| **GGUF model** | — | A single-file model format that bundles weights and metadata for llama.cpp |
| **systemd drop-in** | — | A fragment file that extends a base service unit without modifying the original |
| **ExecStartPost** | — | A systemd directive that runs a command *after* the main process starts |
| **WireGuard** | — | The underlying protocol Tailscale uses for its encrypted tunnels |
| **CUDA** | Compute Unified Device

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:02 AM EST.*
