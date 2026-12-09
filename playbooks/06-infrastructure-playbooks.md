# Infrastructure & Service Playbooks

## Overview

The homelab is managed as code through an Ansible-based Infrastructure-as-Code (IaC) repository at `~/homelab-iac`. Playbooks target specific hosts defined in `inventory.ini` and hardware profiles stored under `hardware/` (e.g., `appliance.yaml`, `maynard-z170n-gaming-5.yaml`, `pihole.yaml`). Every change is committed to Git and applied idempotently via `ansible-playbook`. Playbooks are hardware-agnostic, relying on `ansible_facts`, filesystem UUIDs/labels, and capability checks so they survive hardware upgrades and node migrations without edits.

---

## 1. What Is Installed & Configured

| Host / Group | Key Services & Software | Purpose |
|---|---|---|
| **Pi-hole node** | Pi-hole v6 (FTL), Docker, Docker Compose, Tailscale, raphael-tunnel | DNS sinkhole, container host, VPN mesh, reverse tunnel |
| **Appliance (Alpine)** | dnsmasq, iptables, openssh, python3, git, sudo, bash, curl, openssl | Lightweight network appliance / edge node |
| **z170n (GTX 1080 Ti)** | llama-server, Piper training pipeline, Python ML stack | Local LLM inference & voice model training |
| **All nodes** | Cluster-health monitoring (uptime, disk, memory) | Baseline observability |

---

## 2. What Each Service Does (Plain English)

### Pi-hole v6
Network-wide DNS filtering. Blocks ads, trackers, and unwanted domains before they reach any device. Runs as `pihole-FTL` (systemd), with a Docker Compose stack at `/opt/infra/docker-compose.yml` for companion containers. IPv4 forwarding is enabled via sysctl (`/etc/sysctl.d/99-tailscale.conf`) to support Tailscale subnet routing. Custom dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/` via Ansible templating, and local DNS host entries are configured through `pihole-FTL --config dns.hosts`.

### Alpine Appliance
A minimal edge node running OpenRC (not systemd). Provides DNS resolution via `dnsmasq`, firewall rules via `iptables`, and remote access via `openssh`. Essential OpenRC services (`sshd`, `acpid`, `syslog`) are enabled and started by the playbook. The `maynard` user and `wheel` group are granted passwordless sudo for administrative convenience.

### z170n — Piper Voice Training Pipeline
Deploys a full ML training environment at `/opt/raphael-train/` for fine-tuning the Piper TTS voice model. The playbook installs system audio dependencies (`ffmpeg`, `espeak-ng`, `libsndfile1`), clones the Piper repository, creates a Python virtualenv with the full ML/audio stack (PyTorch Lightning, SpeechBrain, faster-whisper, demucs, librosa), and downloads a base `en_US-amy-medium` checkpoint for transfer learning. A background runner script (`run_training.sh`) pauses `llama-server` during training to free GPU memory, then resumes it afterward.

### Cluster Health
A lightweight Ansible playbook (`cluster-health.yml`) that runs against **all** inventory hosts. It collects system uptime, disk usage (`df -h`), and memory usage (`free -h`) and displays results via `debug` output. This provides a quick observability snapshot without requiring a dedicated monitoring stack.

---

## 3. How It Is Deployed & Wired Together

### Service Bring-Up SOP

Every new service follows a standard lifecycle:

1. **Select target node** from inventory (`orin`, `appliance`, `pi4-worker-01`, etc.)
2. **Prepare directory** on the node (e.g., `/opt/<service>`)
3. **Deploy via Ansible** playbook (`~/homelab-iac/playbooks/<service>.yml`)
4. **Start & enable** the service using systemd or OpenRC
5. **Verify** — health check, review logs, rollback if needed
6. **Post-deploy hygiene** — commit to Git, update wiki

### Key Playbook → Service Mapping

| Playbook | Target Host(s) | What It Deploys |
|---|---|---|
| `pihole.yml` | Pi-hole node | Pi-hole v6, dnsmasq drop-ins, `/opt/infra` dirs |
| `appliance.yml` | `appliance` | Alpine packages, sudoers, OpenRC services |
| `deploy_raphael_train_z170n.yml` | `z170n` | Piper training pipeline + ML venv |
| `cluster-health.yml` | `all` | Uptime/disk/memory checks (read-only) |
| `otterwiki.yml` | Wiki node | OtterWiki container at `/opt/otterwiki/` |

### Data Flow & Wiring

- **DNS**: All network devices point to the Pi-hole node for DNS. dnsmasq on the Alpine appliance provides secondary/edge resolution.
- **VPN Mesh**: Tailscale connects all nodes into a private mesh network. The Pi-hole node runs `raphael-tunnel` for reverse tunnel access.
- **IaC Pipeline**: Changes are authored locally → committed to `~/homelab-iac` → applied via `ansible-playbook -i inventory.ini playbooks/<service>.yml`. Dry runs use `--check --diff` flags before applying.
- **Wiki Migration**: OtterWiki data lives at `/opt/otterwiki/app-data/`. Migration between nodes uses `rsync -aHAX --numeric-ids` to preserve container UIDs, followed by playbook updates to point `pihole.yml` DNS entries at the new node IP.

### Init Systems by Platform

- **Debian/Ubuntu nodes** (Pi-hole, z170n): `systemd` units
- **Alpine appliance**: `OpenRC` services (`sshd`, `acpid`, `syslog`)
- **Containerized services** (OtterWiki, infra stack): Docker Compose managed via `/opt/<service>/docker-compose.yml`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:51 AM EST.*
