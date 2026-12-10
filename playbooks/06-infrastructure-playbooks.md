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
A minimal edge node running OpenRC (not systemd). Provides DNS via `dnsmasq`, firewall rules via `iptables`, and remote access via `openssh`. The `maynard` user and `wheel` group are granted passwordless sudo for operational convenience. Essential OpenRC services (`sshd`, `acpid`, `syslog`) are enabled and started on boot.

### z170n — LLM Inference & Piper Training
The z170n workstation (GTX 1080 Ti) hosts two workloads:

- **llama-server** — local LLM inference endpoint.
- **Piper voice training pipeline** — deployed to `/opt/raphael-train/` with an isolated Python venv. Installs the full ML/audio stack (PyTorch Lightning, SpeechBrain, faster-whisper, demucs, librosa, onnxruntime), clones the Piper repo, downloads a base `en_US-amy-medium` checkpoint, and builds the `monotonic_align` Cython extension. A wrapper script (`run_training.sh`) pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### Cluster Health
A lightweight playbook (`cluster-health.yml`) runs against **all** hosts. It collects uptime, disk usage (`df -h`), and memory usage (`free -h`) and prints them via `debug` — no alerting, just a quick snapshot for observability.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

1. **Edit or create** a playbook in `~/homelab-iac/playbooks/`.
2. **Dry-run** with `--check --diff` against the target inventory.
3. **Apply** with `ansible-playbook -i ~/homelab-iac/inventory.ini <playbook>.yml`.
4. **Verify** service status and logs on the target node.
5. **Commit** changes to Git.

### Key Playbook → Node Mapping

| Playbook | Target Host Group | Init System |
|---|---|---|
| `pihole.yml` | `pihole` | systemd |
| `appliance.yml` | `appliance` | OpenRC |
| `deploy_raphael_train_z170n.yml` | `z170n` | systemd |
| `cluster-health.yml` | `all` | n/a (read-only) |

### Data & Directory Layout

- **Pi-hole node:** `/opt/infra/` (owned by `tunnel_user`) holds Docker Compose stacks and Caddy config. dnsmasq drop-ins live in `/etc/dnsmasq.d/`.
- **z170n:** `/opt/raphael-train/` contains the training venv (`.venv/`), cloned Piper source (`piper/`), base checkpoints (`base_ckpt/`), and the runner script. Raw datasets are copied from `/tmp/raw_dataset.zip`.
- **Appliance:** No persistent app directories; configuration is managed through package defaults and `/etc/sudoers.d/wheel`.

### Recent Changes (Git Log Highlights)

- **`reset_sandbox` tool** added with a mutating-tools confirmation gate and boot-timestamp verification via `inventory.ini`.
- **`create_tool` hardened** with fence/think stripping and syntax retry logic.
- **`pi4-worker-01` renamed to `worker-01`** across telemetry metadata, triage, and inventory.
- **180s background hang-watchdog** wired into task heartbeats and the ticket engine.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:04 PM EST.*
