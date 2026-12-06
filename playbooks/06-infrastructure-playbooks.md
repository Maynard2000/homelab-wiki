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
A systemd-managed reverse tunnel service (via autossh) that exposes lab services to external access or centralises connectivity.

### Raphael Tier-0 Router
A fast local LLM (Qwen2.5-3B-Instruct, Q4_K_M GGUF) running as `raphael-router.service`. It performs initial request triage—routing incoming tasks to the appropriate tier or tool—before heavier processing begins.

### Piper Voice Training Pipeline (z170n)
A full ML training environment on the GTX 1080 Ti. It clones the Piper repo, builds a Cython extension (`monotonic_align`), downloads a base `en_US-amy-medium` checkpoint, and runs transfer learning on a custom dataset.

---

## 3. How It Is Deployed & Wired Together

### 3.1 Ansible Playbook Structure

All playbooks live under `~/homelab-iac/playbooks/`. Each targets a host group from `inventory.ini` and runs with `become: true` (root privileges).

| Playbook | Target | Key Actions |
|---|---|---|
| `pihole.yml` | Pi-hole node | Enables `pihole-FTL`, `docker`, `tailscaled`, `raphael-tunnel` via systemd; runs `docker-compose up -d`; sets `net.ipv4.ip_forward=1` |
| `appliance.yml` | Alpine appliance | Installs packages via `apk`; configures passwordless sudo for `maynard` and `wheel`; enables `sshd`, `acpid`, `syslog` via OpenRC |
| `deploy_tier0_router.yml` | z170n | Downloads Qwen2.5-3B GGUF model; installs `raphael-router.service` systemd unit |
| `deploy_raphael_train_z170n.yml` | z170n | Installs system deps (ffmpeg, espeak-ng, libsndfile); creates `/opt/raphael-train` venv; clones Piper repo; installs ML stack; builds `monotonic_align`; downloads base checkpoint |
| `cluster-health.yml` | All nodes | Gathers uptime, disk usage (`df -h`), and memory usage (`free -h`) for baseline observability |

### 3.2 Systemd Units & Service Management

On the Pi-hole node, four core services are enabled and started via `ansible.builtin.systemd` with `daemon_reload: true`:

- **`pihole-FTL`** — DNS sinkhole daemon
- **`docker`** — Container runtime
- **`tailscaled`** — Tailscale VPN daemon
- **`raphael-tunnel`** — Reverse SSH tunnel (autossh)

On z170n, `raphael-router.service` is installed at `/etc/systemd/system/raphael-router.service` with `After=network.target` dependency.

On the Alpine appliance, OpenRC services (`sshd`, `acpid`, `syslog`) are managed via `ansible.builtin.service`.

### 3.3 Docker Compose Stack

The Pi-hole node runs `docker-compose -f /opt/infra/docker-compose.yml up -d --remove-orphans` to ensure all containerized services are running. The playbook registers the output and only marks the task as `changed` if containers are actually created, recreated, or started.

### 3.4 Network & Data Flow

```
[Client Device] → [Pi-hole DNS] → [Upstream DNS]
       ↓
[Tailscale Mesh] ←→ [All Nodes]
       ↓
[raphael-tunnel] → [External Access]
```

- **DNS flow:** All devices point to Pi-hole as their DNS resolver. Pi-hole filters against blocklists and forwards allowed queries upstream.
- **VPN flow:** Tailscale creates a WireGuard mesh. IPv4 forwarding on the Pi-hole node enables subnet routing, allowing nodes to reach each other's local networks.
- **Tunnel flow:** `raphael-tunnel` uses autossh to maintain a persistent reverse tunnel, exposing lab services externally.

### 3.5 ML Training Pipeline (z170n)

The Piper training pipeline follows this sequence:

1. **System deps** installed via `apt` (ffmpeg, espeak-ng, libsndfile, build-essential)
2. **Directory structure** created at `/opt/raphael-train/{work,base_ckpt}`
3. **Dataset** copied from `/tmp/raw_dataset.zip` to training directory
4. **Piper repo** cloned from GitHub to `/opt/raphael-train/piper`
5. **Python venv** created at `/opt/raphael-train/.venv` with ML stack (PyTorch, librosa, faster-whisper, speechbrain, demucs)
6. **Cython extension** built via `build_monotonic_align.sh`
7. **Base checkpoint** downloaded (en_US-amy-medium, epoch=1999, step=164000)
8. **Training runner** deployed as `run_training.sh` that pauses `llama-server` during training to free GPU memory

### 3.6 OtterWiki Migration Workflow

When migrating OtterWiki to a new node:

1. Stop container on source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update Ansible: Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify: `ansible-playbook ... --check --diff` then apply live
5. Confirm `http://wiki.home` loads correctly before cleanup

### 3.7 Hardware-Agnostic Design

Playbooks use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without edits. The `hardware_inventory` and `discover_nodes` skills serve as the sole source of truth for live hardware specs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:42 UTC.*
