# Tailscale Router Hardening

## Overview

This page documents the Ansible-driven hardening of Tailscale subnet routing on the Pi-hole node, ensuring that the homelab's LAN is reachable over the Tailscale mesh even after reboots or service restarts. It also covers the Tier-0 fast triage router LLM deployment that runs alongside the network stack on the Orin Nano edge node.

---

## 1. What Is Installed & Configured

### Tailscale Subnet Routing (Pi-hole)

The playbook `harden-tailscale-router.yml` targets the **Pi-hole** node and performs two critical tasks:

- **Kernel IP forwarding** — persists `net.ipv4.ip_forward` and `net.ipv6.conf.all.forwarding` set to `1` via `/etc/sysctl.d/99-tailscale.conf`. This allows the Pi-hole box to route packets between the Tailscale interface and the LAN.
- **Systemd drop-in for route advertisement** — creates `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` which appends an `ExecStartPost` command:

```
/usr/bin/tailscale up --advertise-routes=192.168.1.0/24 --accept-dns=false
```

This guarantees that every time `tailscaled` starts, it re-advertises the full `192.168.1.0/24` subnet to the Tailscale coordination server. The `--accept-dns=false` flag prevents Tailscale from overriding Pi-hole's DNS role.

### Tier-0 Router LLM (Orin Nano)

The playbook `deploy_tier0_router.yml` deploys a lightweight Qwen2.5-3B-Instruct model on the Orin Nano for fast triage/routing decisions:

- Precompiled ARM64 SM87 `llama-server` binaries are packaged from `agx-orin` and shipped to `orin-nano`.
- The model file `Qwen2.5-3B-Instruct-Q4_K_M.gguf` is downloaded from Hugging Face.
- A systemd unit `raphael-router.service` is installed and started.

---

## 2. What Each Service Does (Plain English)

| Node | Role |
|------|------|
| `pihole` (`192.168.1.2`) | DNS sinkhole + Tailscale subnet router |
| `orin-nano` (`192.168.1.167`) | Tier-0 fast triage LLM router |
| `agx-orin` (`192.168.1.102`) | Build host for ARM64 llama.cpp binaries |

**Pi-hole as Tailscale Router:** The Pi-hole node acts as a subnet router on the Tailscale network. Any device connected to the tailnet can reach `192.168.1.x` hosts through it without a traditional VPN gateway. The hardening ensures this survives reboots.

**Raphael Router (Tier-0):** A small 3B-parameter language model running on the Orin Nano's GPU (all 99 layers offloaded). It listens on port `8085` with an 8192-token context window. Its job is fast, low-latency triage—classifying incoming requests and routing them to the appropriate downstream LLM or tool.

---

## 3. How It's Deployed & Wired Together

### Ports & Endpoints

- **Tailscale subnet route:** `192.168.1.0/24` advertised via `tailscaled`
- **Raphael Router LLM:** `orin-nano:8085` (HTTP, OpenAI-compatible API)

### Systemd Units

| Unit | Host | Purpose |
|------|------|---------|
| `tailscaled.service.d/advertise-routes.conf` | `pihole` (`192.168.1.2`) | Drop-in enforcing route advertisement |
| `raphael-router.service` | `orin-nano` (`192.168.1.167`) | Tier-0 triage LLM server |

### Data Flow

1. **Remote device → Tailscale → Pi-hole → LAN host:** A tailnet client sends traffic to `192.168.1.x`. Tailscale routes it to the Pi-hole node, which forwards it via IP forwarding to the target LAN device.
2. **Orchestrator → Raphael Router:** The AI orchestrator sends classification requests to `orin-nano:8085`. The 3B model returns a routing decision in milliseconds, avoiding round-trips to larger models.

### Deployment Mechanics

- Both playbooks use `become: true` for root-level access.
- The Tailscale drop-in triggers a `daemon_reload` handler on change.
- The router LLM playbook first archives binaries from `agx-orin` (`192.168.1.102`), fetches them to the control plane, then unarchives on `orin-nano`—avoiding redundant compilation on the target.
- `raphael-router.service` runs as user `maynard` with `LD_LIBRARY_PATH` pointing to the llama.cpp build and CUDA libraries.
- The service is set to `Restart=always` with a 5-second backoff, ensuring high availability for triage requests.

### Network Topology Note

Per directive DIR-004, all nodes remain on a flat Layer 2 network. The VLAN toggle on the GoTake core switch stays **OFF**. Tailscale provides encrypted overlay connectivity without requiring VLAN segmentation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:07 PM EST.*
