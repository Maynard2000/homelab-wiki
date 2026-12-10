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
A minimal edge node running OpenRC (not systemd). Core services include `sshd`, `acpid`, and `syslog`. The `maynard` user and `wheel` group have passwordless sudo. Package management uses `apk` via `community.general.apk`.

### z170n Training Pipeline
Deploys the **Raphael Piper Voice Training Pipeline** at `/opt/raphael-train`. Installs a Python virtualenv with the full ML/audio stack (PyTorch Lightning, SpeechBrain, faster-whisper, librosa, demucs). Clones the Piper repo, downloads a base `en_US-amy-medium` checkpoint, and provides a `run_training.sh` wrapper that pauses `llama-server` during training to free GPU memory.

### Cluster Health
A lightweight playbook (`cluster-health.yml`) that runs against **all hosts**, collecting uptime, disk usage (`df -h`), and memory usage (`free -h`) for quick observability.

---

## 3. How It's Deployed & Wired Together

### Service Bring-Up SOP

1. **Select target node** from inventory (`appliance`, `pi4-worker-01`, etc.).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** playbook from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start & enable** the service using systemd or OpenRC.
5. **Verify** — health check, review logs, rollback if needed.
6. **Post-deploy hygiene** — commit to `homelab-iac`, update wiki.

### Key Playbook → Node Mapping

| Playbook | Target Host(s) | Init System |
|---|---|---|
| `pihole.yml` | Pi-hole node | systemd |
| `appliance.yml` | `appliance` | OpenRC |
| `deploy_raphael_train_z170n.yml` | `z170n` | systemd |
| `cluster-health.yml` | `all` | N/A (read-only) |
| `otterwiki.yml` | OtterWiki host | Docker Compose |

### Data Flow Highlights

- **Pi-hole** manages DNS for the network; dnsmasq drop-ins and `dns.hosts` entries are templated via Ansible variables (`pihole_hosts`, `dnsmasq_configs`).
- **OtterWiki** runs as a Docker container at `/opt/otterwiki/`. Migration uses `rsync -aHAX --numeric-ids` to sync `app-data/` between nodes, followed by playbook updates to `hosts:` and upstream IP in `pihole.yml`.
- **z170n training** copies `raw_dataset.zip` from the control node, builds a Cython extension (`monotonic_align`), and runs training in an isolated venv at `/opt/raphael-train/.venv`.
- **Appliance** uses `community.general.apk` for package management and deploys sudoers rules via validated `lineinfile`/`copy` tasks.

### Recent Changes (Git Log)

- `reset_sandbox` tool added with immutable overlayroot reset, wired into the mutating-tools confirmation gate.
- `pi4-worker-01` renamed to `worker-01` across telemetry, triage, and inventory.
- 180s background hang-watchdog integrated into task heartbeats and the ticket engine.
- `create_tool` hardened with fence/think stripping and syntax retry logic.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:34 PM EST.*
