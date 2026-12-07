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

All playbooks live under `~/homelab-iac/playbooks/`. Each targets a host group from `inventory.ini`:

| Playbook | Target Hosts | Key Actions |
|---|---|---|
| `pihole.yml` | Pi-hole node | Enables `pihole-FTL`, `docker`, `tailscaled`, `raphael-tunnel` via systemd; runs `docker-compose up -d`; sets `net.ipv4.ip_forward=1` |
| `appliance.yml` | Alpine appliance | Installs packages via `apk`; configures passwordless sudo for `maynard` and `wheel`; enables `sshd`, `acpid`, `syslog` via OpenRC |
| `deploy_tier0_router.yml` | z170n | Downloads Qwen2.5-3B GGUF model; installs `raphael-router.service` systemd unit |
| `deploy_raphael_train_z170n.yml` | z170n | Installs system deps (ffmpeg, espeak-ng, libsndfile); creates `/opt/raphael-train` venv; clones Piper repo; installs ML stack; builds `monotonic_align`; downloads base checkpoint |
| `cluster-health.yml` | All nodes | Runs `uptime`, `df -h`, `free -h` and displays results |

### 3.2 Systemd Units & Service Management

On the **Pi-hole node**, four core services are enabled and started via `ansible.builtin.systemd` with `daemon_reload: true`:

- **`pihole-FTL`** — Pi-hole's DNS resolver daemon
- **`docker`** — Container runtime
- **`tailscaled`** — Tailscale VPN daemon
- **`raphael-tunnel`** — Reverse SSH tunnel via autossh

On the **Alpine appliance**, services are managed through **OpenRC** (not systemd): `sshd`, `acpid`, and `syslog`.

On **z170n**, `raphael-router.service` is installed as a custom systemd unit at `/etc/systemd/system/raphael-router.service`, configured to start after `network.target`.

### 3.3 Docker Compose Stack

The Pi-hole node runs a Docker Compose stack from `/opt/infra/docker-compose.yml`. The playbook invokes:

```
docker-compose -f /opt/infra/docker-compose.yml up -d --remove-orphans
```

This is idempotent—the task only registers a change when containers are actually created, recreated, or started. The stack includes **OtterWiki**, whose data lives at `/opt/otterwiki/app-data/` and whose repository is auto-committed at `sandbox:/opt/otterwiki/app-data/repository`.

### 3.4 Network & Data Flow

```
Internet → Pi-hole (DNS filtering) → Local devices
                ↓
         Tailscale mesh (WireGuard)
                ↓
    ┌───────────────────────────────┐
    │  Appliance (dnsmasq/iptables) │
    │  z170n (llama-server, Piper)  │
    │  OtterWiki (wiki.home)        │
    └───────────────────────────────┘
```

- **DNS queries** hit Pi-hole first; blocked domains never resolve.
- **Tailscale** provides private IPv4 connectivity across all nodes. Subnet routing is enabled via `net.ipv4.ip_forward=1`.
- **raphael-tunnel** (autossh) creates a reverse tunnel for external access.
- **OtterWiki** is accessible at `http://wiki.home` (resolved via Pi-hole DNS).

### 3.5 Hardware-Agnostic Design

Playbooks use Ansible `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without edits. The `hardware_inventory` and `discover_nodes` skills serve as the sole source of truth for live hardware specs.

### 3.6 OtterWiki Migration Workflow

When migrating OtterWiki to a new node:

1. Stop the container on the source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`
4. Verify with `ansible-playbook --check --diff`, then apply live
5. Confirm `http://wiki.home` loads before cleaning up the old host

### 3.7 Operational Discipline

- **Search before reading:** Use `grep_repo` to extract matching lines across playbooks rather than reading files sequentially.
- **Dry-run before apply:** Always run `--check --diff` before live changes.
- **Git-sync every change:** All playbook edits are committed and pushed via `git_sync`.
- **Budget awareness:** Monitor context telemetry (`[Pass X/Y · Context Z%]`) and stop tool calls when context exceeds 60%.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:03 PM EST.*
