# Infrastructure & Service Playbooks

## Overview

The homelab is managed as code through an Ansible-based Infrastructure-as-Code (IaC) repository at `~/homelab-iac`. Playbooks target specific hosts defined in `inventory.ini` and hardware profiles stored under `hardware/` (e.g., `appliance.yaml`, `maynard-z170n-gaming-5.yaml`, `pihole.yaml`). Every change is committed to Git and applied idempotently via `ansible-playbook`.

---

## 1. What Is Installed & Configured

| Host / Group | Key Services & Software | Purpose |
|---|---|---|
| **Pi-hole node** | Pi-hole v6 (FTL), Docker, Docker Compose, Tailscale, autossh, raphael-tunnel | DNS sinkhole, container host, VPN mesh, reverse tunnel |
| **Appliance (Alpine)** | dnsmasq, iptables, openssh, python3, git, sudo | Lightweight network appliance / edge node |
| **z170n (GTX 1080 Ti)** | llama-server, Piper training pipeline, Python ML stack (PyTorch, librosa, faster-whisper, speechbrain) | Local LLM inference & voice model training |
| **All nodes** | Cluster-health monitoring (uptime, disk, memory) | Baseline observability |

---

## 2. What Each Service Does (Plain English)

### Pi-hole v6
Network-wide DNS filtering. Blocks ads, trackers, and unwanted domains before they ever reach a device. Configured with custom upstream DNS servers and enabled to load drop-in configs from `/etc/dnsmasq.d`.

### Docker & Docker Compose
Container runtime on the Pi-hole node. Hosts the `/opt/infra/docker-compose.yml` stack (including OtterWiki and other services). Compose manages multi-container apps declaratively.

### Tailscale
Zero-config WireGuard VPN mesh. Enables secure, private networking between all lab nodes regardless of physical location. IPv4 forwarding is enabled (`net.ipv4.ip_forward=1` via `/etc/sysctl.d/99-tailscale.conf`) to allow subnet routing through the Pi-hole node.

### raphael-tunnel
A systemd-managed reverse tunnel service (likely via autossh) that exposes lab services to external access or centralises connectivity.

### Raphael Tier-0 Router
A fast local LLM (Qwen2.5-3B-Instruct, Q4_K_M GGUF) running as `raphael-router.service`. It performs initial request triage—routing incoming tasks to the appropriate tier or tool—before heavier processing begins.

### Piper Voice Training Pipeline (z170n)
A full ML training environment on the GTX 1080 Ti. It clones the Piper repo, builds a Cython extension (`monotonic_align`), downloads a base `en_US-amy-medium` checkpoint, and runs transfer learning on a custom dataset. A wrapper script (`run_training.sh`) pauses `llama-server` during training to free GPU VRAM.

### OtterWiki
A self-hosted wiki (containerised) serving `http://wiki.home`. Data lives in `/opt/otterwiki/app-data/` and is managed via Docker Compose. Migration between hosts uses `rsync -aHAX --numeric-ids`.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

```
Git commit → ansible-playbook (check --diff) → ansible-playbook (live)
```

All playbooks live in `~/homelab-iac/playbooks/`. Before any live apply, changes are validated with `--check --diff` to preview idempotent changes.

### Key Playbooks & Their Wiring

| Playbook | Target | What It Does |
|---|---|---|
| `pihole.yml` | Pi-hole node | Installs packages, enables `pihole-FTL`, `docker`, `tailscaled`, `raphael-tunnel` via systemd; runs Docker Compose; sets sysctl for IP forwarding; configures Pi-hole upstreams |
| `deploy_tier0_router.yml` | Worker node | Downloads Qwen2.5-3B GGUF model; installs `raphael-router.service` systemd unit |
| `deploy_raphael_train_z170n.yml` | z170n | Installs build deps, clones Piper, creates venv, installs ML stack, downloads base checkpoint, deploys training wrapper |
| `appliance.yml` | Alpine appliance | Installs baseline packages via `apk`, configures passwordless sudo, enables `sshd`/`acpid`/`syslog` via OpenRC |
| `cluster-health.yml` | All hosts | Gathers uptime, disk, and memory stats for monitoring |

### Ports & Network Data Flows

- **DNS (port 53):** Pi-hole FTL listens on the Pi-hole node; clients point here as their resolver.
- **VPN (Tailscale):** All nodes join the tailnet; subnet routing through the Pi-hole node allows access to non-Tailscale devices.
- **Reverse tunnel (autossh):** `raphael-tunnel` maintains an outbound SSH tunnel for external reachability.
- **Wiki (port 80):** OtterWiki container serves `http://wiki.home` (resolved via Pi-hole DNS or Tailscale).
- **LLM inference:** `llama-server` on z170n serves the model locally; `raphael-router` on the same or adjacent node handles fast triage.

### Systemd Units Managed

| Unit | Host | Role |
|---|---|---|
| `pihole-FTL` | Pi-hole | DNS engine |
| `docker` | Pi-hole | Container runtime |
| `tailscaled` | Pi-hole | VPN mesh daemon |
| `raphael-tunnel` | Pi-hole | Reverse SSH tunnel |
| `raphael-router.service` | Worker | Tier-0 LLM triage router |

### Data Persistence

- **OtterWiki:** `/opt/otterwiki/app-data/` (rsync'd between hosts during migration).
- **Piper training:** `/opt/raphael-train/` with subdirs `work/`, `base_ckpt/`, and a Python venv at `.venv/`.
- **Pi-hole config:** Managed via `pihole-FTL --config` CLI commands (upstreams, dnsmasq.d loading).

---

## Summary

The entire lab is declaratively managed: hardware profiles in YAML, service configuration in Ansible playbooks, and runtime state enforced through systemd and Docker Compose. Git is the single source of truth—every change flows through commit → check → apply, with Tailscale providing the secure transport layer and Pi-hole anchoring DNS for the whole network.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:51 UTC.*
