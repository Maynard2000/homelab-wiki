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
A minimal edge node running OpenRC. Provides `dnsmasq` for local DNS, `iptables` for firewall rules, and `openssh` for remote access. The `maynard` user and `wheel` group are granted passwordless sudo. Essential OpenRC services (`sshd`, `acpid`, `syslog`) are enabled and started automatically.

### z170n — Piper Voice Training Pipeline
Deployed via `deploy_raphael_train_z170n.yml`. Installs system audio/build dependencies (ffmpeg, espeak-ng, libsndfile), clones the Piper repository, creates a Python virtualenv at `/opt/raphael-train/.venv`, and installs the full ML/audio stack (PyTorch Lightning, SpeechBrain, faster-whisper, librosa, demucs, onnxruntime). A base `en_US-amy-medium` checkpoint is downloaded for transfer learning. A background runner script (`run_training.sh`) pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### Cluster Health
A lightweight playbook (`cluster-health.yml`) runs on **all** nodes. It checks system uptime, disk usage (`df -h`), and memory usage (`free -h`), providing a quick baseline observability snapshot without installing any agents.

---

## 3. How It Is Deployed & Wired Together

### Service Bring-Up SOP

Every new service follows a standard runbook:

1. **Select target node** from inventory (`orin`, `appliance`, `pi4-worker-01`, etc.)
2. **Prepare directory** on the node (e.g., `/opt/<service>`)
3. **Deploy** via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`)
4. **Start & enable** the service using systemd or OpenRC
5. **Verify** — health check, review logs, rollback if needed
6. **Commit** changes to `homelab-iac` and update the wiki

### Key Playbook Paths

| Playbook | Target | What It Does |
|---|---|---|
| `pihole.yml` | Pi-hole node | Installs packages, configures DNS hosts, deploys dnsmasq drop-ins, sets up `/opt/infra` directory structure |
| `appliance.yml` | Appliance | Installs Alpine packages, configures sudoers, enables OpenRC services |
| `deploy_raphael_train_z170n.yml` | z170n | Full Piper training pipeline setup with GPU-aware runner |
| `cluster-health.yml` | All nodes | Uptime, disk, and memory checks |
| `otterwiki.yml` | Wiki node | Deploys OtterWiki container stack |

### Data Flow & Wiring

- **Pi-hole → dnsmasq drop-ins**: Ansible copies templated config files to `/etc/dnsmasq.d/`, then notifies a handler to restart `pihole-FTL`.
- **Pi-hole → DNS hosts**: Local host entries are set via `pihole-FTL --config dns.hosts` with JSON-formatted host lists.
- **Pi-hole → /opt/infra**: Directory structure is created with ownership set to `tunnel_user`, supporting Caddy and Docker Compose stacks.
- **z170n → GPU coordination**: The training runner script detects `llama-server`, pauses it during training, and resumes it after completion to avoid VRAM contention.
- **OtterWiki migration**: Uses `rsync -aHAX --numeric-ids` to sync `/opt/otterwiki/app-data/` between nodes, then updates `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`.

### Idempotency & Safety

All playbooks use `creates:` guards, `changed_when: false` on read-only commands, and `validate:` on sensitive files (sudoers). The `--check --diff` dry-run mode is used before applying changes, ensuring no surprise breakage.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:09 PM EST.*
