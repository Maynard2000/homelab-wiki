# Infrastructure & Service Playbooks

## Overview

The homelab is managed as code through an Ansible-based Infrastructure-as-Code (IaC) repository at `~/homelab-iac`. Playbooks target specific hosts defined in `inventory.ini` and hardware profiles stored under `hardware/` (e.g., `appliance.yaml`, `maynard-z170n-gaming-5.yaml`, `pihole.yaml`). Every change is committed to Git and applied idempotently via `ansible-playbook`. Playbooks are hardware-agnostic, relying on `ansible_facts`, filesystem UUIDs/labels, and capability checks so they survive hardware upgrades and node migrations without edits.

---

## 1. What Is Installed & Configured

| Node / Group | Key Services & Software | Purpose |
|---|---|---|
| **Pi-hole node** | Pi-hole v6 (FTL), Docker, Docker Compose, Tailscale | DNS sinkhole, container host, VPN mesh |
| **Appliance (Alpine)** | dnsmasq, iptables, openssh, python3, git, sudo | Lightweight network appliance / edge node |
| **z170n (GTX 1080 Ti)** | llama-server, Piper training pipeline, Python ML stack | Local LLM inference & voice model training |
| **OtterWiki node** | OtterWiki (Docker Compose), app-data at `/opt/otterwiki/` | Self-hosted wiki, synced into RAG |
| **All nodes** | Cluster-health monitoring (uptime, disk, memory) | Baseline observability |

---

## 2. What Each Service Does (Plain English)

### Pi-hole v6
Network-wide DNS filtering. Blocks ads, trackers, and unwanted domains before they reach any device. Runs as `pihole-FTL` (systemd), with a Docker Compose stack at `/opt/infra/docker-compose.yml` for companion containers. IPv4 forwarding is enabled via sysctl (`/etc/sysctl.d/99-tailscale.conf`) to support Tailscale subnet routing.

### Tailscale Subnet Router
The playbook `harden-tailscale-router.yml` persists Tailscale subnet routing on the Pi-hole node. It:

- Sets `net.ipv4.ip_forward` and `net.ipv6.conf.all.forwarding` to `1` via `/etc/sysctl.d/99-tailscale.conf`
- Creates a systemd drop-in at `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` that enforces `--advertise-routes` on every `tailscaled` start, ensuring the LAN subnet `192.168.1.0/24` is always broadcast to the tailnet

### Alpine Appliance
The `appliance.yml` playbook provisions a minimal Alpine Linux edge node. It installs a curated package list (`dnsmasq`, `iptables`, `openssh`, `python3`, `git`, `curl`, `openssl`, `py3-pip`, `py3-virtualenv`, etc.), configures passwordless sudo for user `maynard` and the `wheel` group, and enables essential OpenRC services (`sshd`, `acpid`, `syslog`). This node acts as a lightweight network utility — DNS caching via dnsmasq, firewall rules via iptables, and a remote-access point via SSH.

### z170n — LLM Inference & Piper Voice Training
The `deploy_raphael_train_z170n.yml` playbook sets up the full Piper voice-model training pipeline on the GPU node:

- **System deps:** `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`
- **Python venv** at `/opt/raphael-train/.venv` with ML stack: `numpy`, `scipy`, `soundfile`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`
- **Piper repo** cloned from `github.com/rhasspy/piper` into `/opt/raphael-train/piper`
- **Base checkpoint** (`en_US-amy-medium`, epoch 1999, step 164000) downloaded for transfer learning
- **Training wrapper** (`run_training.sh`) that pauses `llama-server` during training to free GPU VRAM, then resumes it afterward

### OtterWiki
A self-hosted wiki running via Docker Compose at `/opt/otterwiki/docker-compose.yml`. Application data lives in `/opt/otterwiki/app-data/`. OtterWiki content is synced into the RAG pipeline on every commit (see recent commit `aafa184`), making wiki pages searchable by the AI assistant. Migration between nodes is documented in `migrate-otterwiki.md`: stop the container, `rsync -aHAX --numeric-ids` the app-data directory, update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify `http://wiki.home` loads correctly.

### Cluster Health
The `cluster-health.yml` playbook runs against `hosts: all` and collects uptime (`uptime`), disk usage (`df -h`), and memory usage (`free -h`), displaying results via `debug` tasks. This provides a quick, zero-dependency observability snapshot across every node.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

1. **Inventory & Hardware Profiles** — `inventory.ini` maps hostnames to IPs; `hardware/*.yaml` files describe node capabilities (GPU, RAM, disk).
2. **Playbook Execution** — Run `ansible-playbook -i ~/homelab-iac/inventory.ini playbooks/<name>.yml`. Use `--check --diff` for dry runs.
3. **Idempotency** — Every task uses `creates:`, `state: present`, or conditional checks so re-runs are safe.

### Key Ports & Data Flows

- **Pi-hole (port 53):** DNS queries from all LAN devices route here; blocked domains return `0.0.0.0`
- **Tailscale (UDP 41641):** WireGuard-based mesh VPN; subnet router advertises `192.168.1.0/24`
- **OtterWiki (port 80 via Docker):** Served at `http://wiki.home`; content synced to Qdrant vector DB for RAG search
- **llama-server (z170n):** Local LLM inference endpoint; training pipeline pauses it to reclaim GPU memory

### Systemd & Service Units

| Service | Unit / Mechanism | Node |
|---|---|---|
| `pihole-FTL` | systemd | Pi-hole |
| `tailscaled` | systemd + drop-in `advertise-routes.conf` | Pi-hole |
| `sshd`, `acpid`, `syslog` | OpenRC | Appliance |
| Docker Compose (OtterWiki) | Docker daemon | OtterWiki node |
| `llama-server` | manual/script | z170n |

### Recent Hardening & Refactors

- **Watchdog & Tickets:** 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction (`dac8ccd`)
- **Harness State Machine:** Refactored to a 4-phase model — PLAN → VALIDATE → EXECUTE → UPDATE_STATE (`3b90bcc`)
- **RAG Sync:** `sync_rag` now includes OtterWiki and sends deleted document paths during incremental sync (`dfe0085`, `aafa184`)
- **Tool Safety:** `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS` (`f29edaa`)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is defined in Git-tracked Ansible playbooks — no manual server config |
| **DNS** | Domain Name System | Pi-hole intercept

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:46 PM EST.*
