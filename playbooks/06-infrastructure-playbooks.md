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

| Playbook | Target Hosts | Key Actions |
|---|---|---|
| `pihole.yml` | Pi-hole node | Enables `pihole-FTL`, `docker`, `tailscaled`, `raphael-tunnel` via systemd; runs `docker-compose up -d`; sets `net.ipv4.ip_forward=1` |
| `appliance.yml` | Appliance (Alpine) | Installs packages via `apk`; configures passwordless sudo for `maynard` and `wheel`; enables `sshd`, `acpid`, `syslog` via OpenRC |
| `deploy_tier0_router.yml` | z170n | Downloads Qwen2.5-3B GGUF model; installs `raphael-router.service` systemd unit |
| `deploy_raphael_train_z170n.yml` | z170n | Installs system deps (ffmpeg, espeak-ng, libsndfile); creates `/opt/raphael-train` venv; clones Piper repo; installs ML stack; builds `monotonic_align`; downloads base checkpoint |
| `cluster-health.yml` | All nodes | Gathers uptime, disk usage (`df -h`), and memory usage (`free -h`) as read-only checks |

### 3.2 Systemd Units & Services

| Unit | Host | Role |
|---|---|---|
| `pihole-FTL.service` | Pi-hole | DNS sinkhole daemon |
| `docker.service` | Pi-hole | Container runtime |
| `tailscaled.service` | Pi-hole | Tailscale VPN mesh node |
| `raphael-tunnel.service` | Pi-hole | Reverse SSH tunnel via autossh |
| `raphael-router.service` | z170n | Tier-0 LLM triage router (Qwen2.5-3B) |
| `sshd`, `acpid`, `syslog` | Appliance | OpenRC-managed baseline services |

All systemd units are enabled and started via Ansible's `ansible.builtin.systemd` module with `daemon_reload: true`.

### 3.3 Data Flows & Networking

```
[Client Device] → DNS query → [Pi-hole (DNS sinkhole)]
                                    ↓ (allowed)
                              [Upstream DNS]
                                    ↓
[Pi-hole] ← Tailscale mesh → [All lab nodes]
    ↓
[docker-compose stack] → OtterWiki, other services
    ↓
[raphael-tunnel] → External access / centralised connectivity
```

- **DNS path:** All devices point to the Pi-hole node for DNS. Pi-hole blocks known ad/tracker domains and forwards legitimate queries upstream.
- **VPN mesh:** Tailscale provides WireGuard-encrypted connectivity between nodes. IPv4 forwarding on the Pi-hole node enables subnet routing.
- **Container stack:** Docker Compose at `/opt/infra/docker-compose.yml` orchestrates multi-container services (OtterWiki, etc.) on the Pi-hole node.
- **Tier-0 triage:** Incoming requests hit `raphael-router.service` on z170n, which uses the Qwen2.5-3B model for fast initial routing before dispatching to heavier tiers.
- **Training pipeline:** The Piper pipeline on z170n uses a dedicated venv at `/opt/raphael-train/.venv`, clones the Piper repo to `/opt/raphael-train/piper`, and runs training with a wrapper script (`run_training.sh`) that pauses `llama-server` during GPU-intensive training to avoid resource contention.

### 3.4 Deployment Workflow

1. **Edit playbooks** in `~/homelab-iac/playbooks/`.
2. **Dry-run** with `ansible-playbook -i ~/homelab-iac/inventory.ini <playbook> --check --diff`.
3. **Apply** by removing `--check --diff`.
4. **Commit & push** changes via `git_sync`.

Hardware-agnostic patterns are enforced: playbooks use `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades and node migrations without edits.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 00:37 UTC.*
