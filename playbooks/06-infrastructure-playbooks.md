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
| **Tier-0 Router node** | Qwen2.5-3B-Instruct Q4_K_M GGUF, raphael-router.service | Fast local LLM triage/routing |
| **All nodes** | Cluster-health monitoring (uptime, disk, memory) | Baseline observability |

---

## 2. What Each Service Does (Plain English)

### Pi-hole v6
Network-wide DNS filtering. Blocks ads, trackers, and unwanted domains before they reach any device. Runs as `pihole-FTL` (systemd), with a Docker Compose stack at `/opt/infra/docker-compose.yml` for companion containers. IPv4 forwarding is enabled via sysctl (`/etc/sysctl.d/99-tailscale.conf`) to support Tailscale subnet routing. Custom dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/` and local DNS host entries are configured via `pihole-FTL --config dns.hosts`.

### Appliance (Alpine)
A minimal edge node running `dnsmasq` for lightweight DNS/DHCP and `iptables` for firewall rules. Managed via OpenRC (not systemd). Essential services (`sshd`, `acpid`, `syslog`) are enabled and started automatically. The `maynard` user and `wheel` group have passwordless sudo for administrative access.

### z170n — Piper Voice Training Pipeline
Deployed via `deploy_raphael_train_z170n.yml`, this playbook sets up a full ML training environment at `/opt/raphael-train/`:

- **System deps:** ffmpeg, espeak-ng, libsndfile, build-essential
- **Python venv** at `/opt/raphael-train/.venv` with PyTorch Lightning, SpeechBrain, faster-whisper, librosa, demucs, and the full ML/audio stack
- **Piper repo** cloned from GitHub for training scripts
- **Base checkpoint** (`en_US-amy-medium`) downloaded for transfer learning
- **Background runner** (`run_training.sh`) that pauses `llama-server` during training to free GPU memory, then resumes it afterward

### Cluster Health
The `cluster-health.yml` playbook runs against **all hosts** and collects uptime, disk usage (`df -h`), and memory usage (`free -h`) as a baseline observability check.

---

## 3. How It's Deployed & Wired Together

### Service Bring-Up SOP

Every new service follows a standard runbook:

1. **Select target node** (e.g., `orin`, `appliance`, `pi4-worker-01`)
2. **Prepare directory** — create `/opt/<service>` on the node
3. **Deploy via Ansible** — run `~/homelab-iac/playbooks/<service>.yml`
4. **Start & enable** — use systemd (Debian/Ubuntu) or OpenRC (Alpine)
5. **Verify** — health check, review logs, rollback if needed
6. **Post-deploy hygiene** — commit to Git, update wiki

### Key Playbook → Service Mapping

| Playbook | Target | What It Does |
|---|---|---|
| `pihole.yml` | Pi-hole node | Installs packages, configures DNS hosts, deploys dnsmasq drop-ins, creates `/opt/infra` directory tree |
| `appliance.yml` | Appliance | Installs Alpine packages via `apk`, configures sudoers, enables OpenRC services |
| `deploy_raphael_train_z170n.yml` | z170n | Full ML training environment setup with GPU-aware runner |
| `cluster-health.yml` | All nodes | Uptime, disk, and memory health check |
| `otterwiki.yml` | Wiki node | Deploys OtterWiki container; data synced via `rsync` during migrations |

### Data Flow & Integration

- **DNS resolution** flows through Pi-hole → dnsmasq drop-ins → upstream resolvers
- **Tailscale** provides the VPN mesh connecting all nodes; the Pi-hole node acts as a subnet router
- **OtterWiki** runs as a Docker container at `/opt/otterwiki/`; migrations use `rsync -aHAX --numeric-ids` to preserve permissions, then update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`
- **z170n training** coordinates with `llama-server` — the runner script pauses inference during training and resumes it after, preventing GPU OOM conflicts
- **All Ansible runs** are idempotent and dry-run capable with `--check --diff` against `inventory.ini`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:45 AM EST.*
