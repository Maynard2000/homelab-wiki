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
| **OtterWiki node** | OtterWiki (Docker Compose), app-data at `/opt/otterwiki/` | Self-hosted wiki, synced into RAG |
| **All nodes** | Cluster-health monitoring (uptime, disk, memory) | Baseline observability |

---

## 2. What Each Service Does (Plain English)

### Pi-hole v6
Network-wide DNS filtering. Blocks ads, trackers, and unwanted domains before they reach any device. Runs as `pihole-FTL` (systemd), with a Docker Compose stack at `/opt/infra/docker-compose.yml` for companion containers. IPv4 forwarding is enabled via sysctl (`/etc/sysctl.d/99-tailscale.conf`) to support Tailscale subnet routing. Custom dnsmasq drop-in files are deployed to `/etc/dnsmasq.d/` for local DNS records (e.g., `wiki.home`).

### Tailscale Subnet Router
The Pi-hole node doubles as a Tailscale subnet router, advertising `192.168.1.0/24` over the VPN mesh. A systemd drop-in at `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` enforces `--advertise-routes` on every `tailscaled` start, ensuring routes survive reboots. Sysctl keys `net.ipv4.ip_forward` and `net.ipv6.conf.all.forwarding` are persisted in `/etc/sysctl.d/99-tailscale.conf`.

### Alpine Appliance
A minimal edge node running OpenRC (not systemd). The `appliance.yml` playbook installs a lean package set (`dnsmasq`, `iptables`, `openssh`, `python3`, `git`, `curl`, `openssl`) via `community.general.apk`. It configures passwordless sudo for user `maynard` and the `wheel` group, and enables essential OpenRC services: `sshd`, `acpid`, and `syslog`.

### z170n — Piper Voice Training Pipeline
The `deploy_raphael_train_z170n.yml` playbook deploys a full voice-model training environment at `/opt/raphael-train/`:

- **System deps**: `ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`, `python3-venv`
- **Python venv** at `/opt/raphael-train/.venv` with ML stack: `numpy`, `scipy`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`
- **Piper repo** cloned from `github.com/rhasspy/piper` into `/opt/raphael-train/piper/`
- **Base checkpoint** (`en_US-amy-medium`) downloaded for transfer learning into `/opt/raphael-train/base_ckpt/`
- **Training wrapper** (`run_training.sh`) that pauses `llama-server` during GPU-intensive training to avoid OOM

### OtterWiki
A self-hosted wiki deployed via Docker Compose at `/opt/otterwiki/`. Application data lives in `/opt/otterwiki/app-data/`. OtterWiki content is synced into the RAG pipeline (`sync_rag`) and Qdrant vector store on every commit, making wiki pages searchable by the LLM. Migration between nodes uses `rsync -aHAX --numeric-ids` to preserve container UIDs.

### Cluster Health
The `cluster-health.yml` playbook runs against `hosts: all` and collects uptime (`uptime`), disk usage (`df -h`), and memory usage (`free -h`), displaying results via `debug` tasks. This provides a quick observability snapshot across every node in a single command.

---

## 3. How It Is Deployed & Wired Together

### Playbook Structure

| Playbook File | Target Host(s) | Role |
|---|---|---|
| `playbooks/pihole.yml` | `pihole` | DNS, Docker, Tailscale |
| `appliance.yml` | `appliance` | Alpine edge node |
| `deploy_raphael_train_z170n.yml` | `z170n` | Voice training |
| `playbooks/otterwiki.yml` | OtterWiki node | Wiki service |
| `cluster-health.yml` | `all` | Observability |
| `harden-tailscale-router.yml` | `pihole` | Subnet routing |

### Key Deployment Patterns

- **Idempotency**: Every task uses `state: present`, `creates:` guards, or `changed_when: false` so re-runs are safe.
- **Hardware profiles**: Stored under `hardware/` (e.g., `appliance.yaml`, `maynard-z170n-gaming-5.yaml`), decoupling playbooks from specific hardware.
- **Dry-run validation**: `ansible-playbook --check --diff` is used before applying changes (e.g., during OtterWiki migration).
- **Secret redaction**: Recent commits added secret redaction to watchdog and ticket systems, preventing credential leakage in logs.
- **Harness state machine**: The automation harness uses a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) with a 2-stage stall abort and ticket deduplication.

### Data Flow: Wiki → RAG → LLM

1. Content is written in OtterWiki (Docker Compose at `/opt/otterwiki/`).
2. On every Git commit, `sync_rag` ingests wiki pages and syncs embeddings to Qdrant.
3. Deleted document paths are sent during incremental sync to keep the vector store clean.
4. The LLM queries Qdrant via `rag_search` for Retrieval-Augmented Generation responses.

### Network Wiring

- **Tailscale mesh** connects all nodes over WireGuard.
- **Pi-hole** acts as DNS for the entire `192.168.1.0/24` LAN and advertises that subnet via Tailscale.
- **dnsmasq** on the Alpine appliance provides additional local DNS resolution.
- **`wiki.home`** resolves via Pi-hole's custom dnsmasq drop-in to the OtterWiki container.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is defined in Ansible YAML playbooks, version-controlled in Git. No manual server config. |
| **DNS** | Domain Name System | Pi-hole intercepts all DNS queries to block ads/trackers and resolve local names like `wiki.home`. |
| **VPN** | Virtual Private Network | Tailscale creates an encrypted mesh VPN connecting all nodes, enabling remote access. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:13 AM EST.*
