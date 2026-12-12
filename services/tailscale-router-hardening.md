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
- Fetches the archive to the Ansible control plane for transfer to the target node.

**Phase 2 — Deploy on `orin-nano`:**
- Creates `/opt/llama.cpp/build` and `/opt/models` directories (owned by `maynard`).
- Unarchives the precompiled ARM64 SM87 binaries into `/opt/llama.cpp/build/`.
- Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/`.
- Installs a systemd unit `raphael-router.service` that launches `llama-server` on port **8085** with `--ctx-size 8192` and `--n-gpu-layers 99` (full GPU offload).
- Enables and starts the service immediately.

---

## 2. What Each Service Does in Plain English

| Component | Host | Role |
|-----------|------|------|
| `tailscaled` (hardened) | `pihole` (`192.168.1.2`) | Advertises LAN subnet over mesh VPN |
| `raphael-router.service` | `orin-nano` | Fast local LLM for intent triage |

**Tailscale Subnet Routing (Pi-hole):** Without this, you could only reach individual devices on the LAN if they themselves ran Tailscale. By advertising `192.168.1.0/24`, the Pi-hole node acts as a gateway—any Tailscale client anywhere in the world can reach *any* device on the local network through it. The `--accept-dns=false` flag is critical: Pi-hole is the authoritative DNS resolver for the lab, and Tailscale's MagicDNS must not override it.

**Tier-0 Router LLM (Orin Nano):** This is the fastest inference path in the homelab. Qwen2.5-3B-Instruct quantized to Q4_K_M runs entirely on the Orin Nano's GPU (all 99 layers offloaded) and serves as a triage classifier. When a user query arrives, this small model decides which downstream service or agent should handle it—routing decisions that would be too slow on a larger model. The 8192-token context window is sufficient for classification prompts.

---

## 3. How It Is Deployed & Wired Together

### Ports & Endpoints

| Service | Port | Protocol |
|---------|------|----------|
| `llama-server` (router) | 8085 | HTTP (OpenAI-compatible) |
| `tailscaled` | 41641 | UDP (WireGuard) |

### Data Flow

1. **Remote access path:** External Tailscale client → Tailscale coordination server → Pi-hole subnet route → LAN device (any `192.168.1.x` host).
2. **Router LLM path:** Upstream orchestrator → HTTP POST to `orin-nano:8085` → Qwen2.5-3B classifies intent → response routes to appropriate downstream service.

### Systemd Units

- **`tailscaled.service.d/advertise-routes.conf`** — drop-in on Pi-hole; `ExecStartPost` re-advertises routes on every daemon start. Survives reboots without manual intervention.
- **`raphael-router.service`** — full unit on Orin Nano; `Restart=always` with `RestartSec=5` ensures the LLM server self-heals. `LD_LIBRARY_PATH` includes CUDA libs for GPU acceleration.

### Ansible Playbook Execution

Both playbooks live in `~/homelab-iac` and are run from the control plane:

```bash
ansible-playbook harden-tailscale-router.yml
ansible-playbook deploy_tier0_router.yml
```

The `harden-tailscale-router.yml` playbook uses `become: true` (root) for sysctl and systemd operations. The `deploy_tier0_router.yml` runs as user `maynard` on Orin Nano (no root needed for the service itself, though `become: true` is set for the systemd unit installation).

### Health Monitoring

The `cluster_health.py` tool in `lab-runner/tools/` actively monitors the Pi-hole node's Tailscale status. If it detects `tailscale: unhealthy`, it fires a push notification:

> *"pihole subnet route 192.168.1.0/24 dropped or tailscaled unhealthy"*

This ensures the subnet route doesn't silently disappear—a common failure mode when Tailscale coordination server policies change or the node re-authenticates.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **VPN** | Virtual Private Network | Tailscale creates an encrypted mesh VPN connecting all homelab nodes regardless of physical location. |
| **LAN** | Local Area Network | The `192.168.1.0/24` subnet that Tailscale advertises so remote clients can reach local devices. |
| **LLM** | Large Language Model | Qwen2.5-3B is a small LLM used for fast intent classification (triage routing). |
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp for efficient CPU/GPU inference. |
| **SM87** | Streaming Multiprocessor 8.7 | NVIDIA GPU compute capability of the Orin Nano's Ampere-based GPU; binaries are compiled specifically for this architecture. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's parallel computing platform; `LD_LIBRARY_PATH` includes CUDA libs so llama-server can offload all layers to GPU. |
| **IaC** | Infrastructure as Code | Both deployments are declarative Ansible playbooks—reproducible, version-controlled, and idempotent. |
| **sysctl**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:34 AM EST.*
