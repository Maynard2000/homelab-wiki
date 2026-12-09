# Infrastructure & Service Playbooks

## Overview

The homelab is managed as code through an Ansible-based Infrastructure-as-Code (IaC) repository at `~/homelab-iac`. Playbooks target specific hosts defined in `inventory.ini` and hardware profiles stored under `hardware/` (e.g., `appliance.yaml`, `maynard-z170n-gaming-5.yaml`, `pihole.yaml`). Every change is committed to Git and applied idempotently via `ansible-playbook`. Playbooks are hardware-agnostic, relying on `ansible_facts`, filesystem UUIDs/labels, and capability checks so they survive hardware upgrades and node migrations without edits.

---

## 1. What Is Installed & Configured

| Node / Group | Key Services & Software | Purpose |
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
A minimal edge node running OpenRC (not systemd). Provides lightweight DNS via `dnsmasq`, firewall rules via `iptables`, and remote access via `openssh`. The user `maynard` and the `wheel` group are granted passwordless sudo. Essential OpenRC services (`sshd`, `acpid`, `syslog`) are enabled and started automatically.

### z170n — Piper Voice Training Pipeline
A dedicated GPU workstation running the **Piper** text-to-speech training pipeline. The playbook (`deploy_raphael_train_z170n.yml`) sets up:

- **System deps:** `ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`
- **Python venv** at `/opt/raphael-train/.venv` with ML stack: `numpy`, `scipy`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`
- **Piper repo** cloned to `/opt/raphael-train/piper` with `piper-train` installed and the `monotonic_align` Cython extension built
- **Base checkpoint** (`en_US-amy-medium`) downloaded for transfer learning
- **Background runner** (`run_training.sh`) that pauses `llama-server` during training to free GPU VRAM, then resumes it afterward

### Cluster Health
A lightweight playbook (`cluster-health.yml`) runs against **all hosts**, collecting uptime, disk usage (`df -h`), and memory usage (`free -h`) for quick observability without a full monitoring stack.

---

## 3. How It Is Deployed & Wired Together

### Service Bring-Up SOP

Every new service follows a standard runbook:

1. **Select node** from inventory (`orin`, `appliance`, `pi4-worker-01`, etc.)
2. **Prepare directory** on the target node (e.g., `/opt/<service>`)
3. **Deploy** via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`)
4. **Start & enable** using the node's init system (systemd or OpenRC)
5. **Verify** — health check, review logs, rollback if needed
6. **Commit** changes to `homelab-iac` and update the wiki

### Key Playbook → Service Mapping

| Playbook | Target | What It Manages |
|---|---|---|
| `pihole.yml` | Pi-hole node | Pi-hole v6, dnsmasq drop-ins, `/opt/infra` dirs |
| `appliance.yml` | Appliance | Alpine packages, sudoers, OpenRC services |
| `deploy_raphael_train_z170n.yml` | z170n | Piper training pipeline, venv, checkpoints |
| `cluster-health.yml` | All hosts | Uptime, disk, memory checks |
| `otterwiki.yml` | Wiki node | OtterWiki container deployment |

### Data Flow & Wiring

- **DNS:** All network devices point to the Pi-hole node for DNS resolution. Custom host entries and dnsmasq drop-ins extend or override upstream records.
- **Container stack:** Docker Compose at `/opt/infra/docker-compose.yml` manages companion services (e.g., Caddy reverse proxy under `/opt/infra/caddy`).
- **OtterWiki migration:** The wiki runs as a Docker container at `/opt/otterwiki/`. Migration between nodes uses `rsync -aHAX --numeric-ids` to sync `app-data/`, followed by playbook updates to `otterwiki.yml` and `pihole.yml` (upstream IP).
- **GPU scheduling:** The `run_training.sh` wrapper on z170n coordinates with `llama-server` — pausing inference during training to avoid VRAM contention, then resuming automatically.
- **Ansible idempotency:** All playbooks use `creates:` guards, `changed_when: false` on read-only commands, and `validate:` on sensitive files (sudoers) to ensure safe re-runs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:03 AM EST.*
