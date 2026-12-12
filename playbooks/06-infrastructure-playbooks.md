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

- Sets `net.ipv4.ip_forward` and `net.ipv6.conf.all.forwarding` to `1` via `/etc/sysctl.d/99-tailscale.conf`.
- Creates a systemd drop-in at `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` that enforces route advertisement on every `tailscaled` start, ensuring the `192.168.1.0/24` LAN subnet is always reachable over the VPN mesh.

### Alpine Appliance
A minimal edge node configured by `appliance.yml`. Installs a lean package set (dnsmasq, iptables, openssh, python3, git, curl, openssl) via `community.general.apk`. Configures passwordless sudo for user `maynard` and the `wheel` group, and enables essential OpenRC services: `sshd`, `acpid`, and `syslog`.

### z170n — LLM Inference & Piper Voice Training
The heaviest node. The playbook `deploy_raphael_train_z170n.yml` deploys the full Piper voice-training pipeline:

- **System deps**: ffmpeg, espeak-ng, libsndfile, build-essential, python3-venv.
- **Python venv** at `/opt/raphael-train/.venv` with the full ML stack: PyTorch Lightning, librosa, demucs, speechbrain, faster-whisper, onnxruntime.
- **Piper repo** cloned from `github.com/rhasspy/piper` into `/opt/raphael-train/piper`.
- **Base checkpoint**: `en_US-amy-medium` downloaded for transfer learning.
- **Training wrapper** (`run_training.sh`): pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### OtterWiki
A self-hosted wiki running via Docker Compose at `/opt/otterwiki/docker-compose.yml`. Application data lives in `/opt/otterwiki/app-data/`. OtterWiki content is synced into the RAG pipeline on every commit (via `sync_rag`), making wiki pages searchable by the AI assistant.

### Cluster Health
The `cluster-health.yml` playbook runs against `hosts: all` and collects uptime, disk usage (`df -h`), and memory usage (`free -h`) from every node. Read-only, no changes made — pure observability.

---

## 3. How It's Deployed & Wired Together

### Ansible Inventory & Hardware Profiles

Hosts are defined in `inventory.ini`. Hardware-specific variables live under `hardware/` (e.g., `appliance.yaml`, `maynard-z170n-gaming-5.yaml`, `pihole.yaml`). Playbooks reference hosts by group name (`hosts: pihole`, `hosts: appliance`) and use `ansible_facts` for hardware detection, making them portable across migrations.

### Key Playbooks & Their Targets

| Playbook | Target Host(s) | What It Does |
|---|---|---|
| `pihole.yml` | `pihole` | Installs Pi-hole v6, Docker, companion stack |
| `harden-tailscale-router.yml` | `pihole` | Persists Tailscale subnet routing + sysctl |
| `appliance.yml` | `appliance` | Alpine baseline: dnsmasq, iptables, sudo |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper training pipeline + ML stack |
| `otterwiki.yml` | OtterWiki node | Deploys OtterWiki via Docker Compose |
| `cluster-health.yml` | `all` | Read-only uptime/disk/memory check |

### Data Flow: OtterWiki → RAG

1. Wiki content is edited and committed to Git.
2. On every commit, `sync_rag` runs and includes OtterWiki pages.
3. Qdrant (vector database) is synced to keep embeddings current.
4. Deleted document paths are sent during incremental sync to keep the index clean.

### OtterWiki Migration Procedure

When moving OtterWiki to a new node (documented in `migrate-otterwiki.md`):

1. **Stop** the container on the source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`.
2. **Sync** data with `rsync -aHAX --numeric-ids` to preserve container UIDs.
3. **Update** `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`.
4. **Verify** with `--check --diff`, then apply and confirm `http://wiki.home` loads.

### Recent Hardening & Refactors

- **Watchdog & tickets**: 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction added.
- **Harness state machine**: Refactored into a 4-phase model — PLAN → VALIDATE → EXECUTE → UPDATE_STATE.
- **Tool safety invariant**: Synced with `harness_policy.MUTATING_TOOLS` to prevent unsafe mutations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is defined in Git-tracked Ansible playbooks — no manual server config. |
| **DNS** | Domain Name System | Pi-hole intercepts DNS queries to block ads/trackers network-wide. |
| **VPN** | Virtual Private Network | Tailscale creates an encrypted mesh so all nodes are reachable remotely. |
| **VRAM** | Video RAM | GPU memory on the GTX 1080 Ti; training pauses llama-server to free it. |
| **RAG** | Retrieval-Augmented Generation | Wiki and doc content is indexed into Qdrant so the AI can search it. |
| **ML** | Machine Learning | The z170n runs Py

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:15 AM EST.*
