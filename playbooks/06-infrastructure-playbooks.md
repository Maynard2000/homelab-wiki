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
A minimal edge node running OpenRC (not systemd). Provides `dnsmasq` for local DNS, `iptables` for firewall rules, and `openssh` for remote access. The `maynard` user and `wheel` group are granted passwordless sudo. Essential OpenRC services (`sshd`, `acpid`, `syslog`) are enabled and started automatically.

### z170n — Piper Voice Training Pipeline
Deployed via `deploy_raphael_train_z170n.yml`, this playbook sets up a full ML training environment at `/opt/raphael-train`:

- **System deps:** `ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`
- **Python venv** at `/opt/raphael-train/.venv` with PyTorch Lightning, SpeechBrain, faster-whisper, librosa, demucs, and the full audio/ML stack
- **Piper repo** cloned from `github.com/rhasspy/piper` with `monotonic_align` Cython extension built
- **Base checkpoint** (`en_US-amy-medium`) downloaded for transfer learning
- **Background runner** (`run_training.sh`) that pauses `llama-server` during training to free GPU VRAM, then resumes it afterward

### Cluster Health
A lightweight playbook (`cluster-health.yml`) runs against **all hosts**, collecting uptime, disk usage (`df -h`), and memory usage (`free -h`) for quick observability without a full monitoring stack.

---

## 3. How It Is Deployed & Wired Together

### Service Bring-Up SOP

Every new service follows a standard runbook:

1. **Select target node** (e.g., `orin`, `appliance`, `pi4-worker-01`)
2. **Prepare directory** on the node (e.g., `/opt/<service>`)
3. **Deploy via Ansible** playbook (`~/homelab-iac/playbooks/<service>.yml`)
4. **Start & enable** the service using systemd or OpenRC
5. **Verify** — health check, review logs, rollback if needed
6. **Post-deploy hygiene** — commit to Git, update wiki

### Key Playbook → Node Mapping

| Playbook | Target Host(s) | Init System |
|---|---|---|
| `pihole.yml` | Pi-hole node | systemd |
| `appliance.yml` | Appliance | OpenRC |
| `deploy_raphael_train_z170n.yml` | z170n | manual / script |
| `cluster-health.yml` | all | n/a (read-only) |

### Data Flows & Directory Layout

- **Pi-hole node:** `/opt/infra/` (owned by `tunnel_user`) holds Docker Compose stacks and Caddy config. dnsmasq drop-ins live at `/etc/dnsmasq.d/`.
- **z170n:** `/opt/raphael-train/` contains `work/`, `base_ckpt/`, the cloned `piper/` repo, and the `.venv` virtual environment. Raw datasets are copied from `/tmp/raw_dataset.zip` on the control node.
- **Appliance:** No persistent app directories — stateless edge node managed entirely through package installs and OpenRC service units.

### Migration Pattern (OtterWiki Example)

When migrating a containerized service between nodes:

1. Stop the container on the source (`docker-compose down`)
2. `rsync -aHAX --numeric-ids` the app data to the target
3. Update `hosts:` in the relevant playbook and upstream IP in `pihole.yml`
4. Run `ansible-playbook --check --diff` to verify, then apply
5. Confirm the service loads correctly (e.g., `http://wiki.home`)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:56 PM EST.*
