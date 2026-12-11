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
The `harden-tailscale-router.yml` playbook persists Tailscale subnet routing on the Pi-hole node. It:
- Sets `net.ipv4.ip_forward` and `net.ipv6.conf.all.forwarding` to `1` via sysctl.
- Creates a systemd drop-in at `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` that enforces `--advertise-routes` on every `tailscaled` start, ensuring the `192.168.1.0/24` LAN subnet is always broadcast to the tailnet.

### Alpine Appliance
A minimal edge node running Alpine Linux with OpenRC init. The `appliance.yml` playbook installs a lean package set (dnsmasq, iptables, openssh, python3, git, curl, openssl) and configures passwordless sudo for the `maynard` user and `wheel` group. Essential OpenRC services (`sshd`, `acpid`, `syslog`) are enabled and started.

### z170n — Piper Voice Training Pipeline
The `deploy_raphael_train_z170n.yml` playbook deploys a full text-to-speech (TTS) model training environment on the GPU node:

- **System deps**: ffmpeg, espeak-ng, libsndfile, build-essential, python3-venv.
- **Python venv** at `/opt/raphael-train/.venv` with numpy, scipy, librosa, demucs, speechbrain, faster-whisper, pytorch-lightning, onnxruntime.
- **Piper repo** cloned to `/opt/raphael-train/piper` from `github.com/rhasspy/piper`.
- **Base checkpoint**: `en_US-amy-medium` downloaded for transfer learning.
- **Training wrapper** (`run_training.sh`): pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### OtterWiki
A self-hosted wiki deployed via Docker Compose at `/opt/otterwiki/`. Application data lives in `/opt/otterwiki/app-data/`. OtterWiki content is synced into the RAG pipeline (`sync_rag`) and Qdrant vector store on every commit, making wiki pages searchable by the AI assistant.

### Cluster Health
The `cluster-health.yml` playbook runs against all hosts, collecting uptime, disk usage (`df -h`), and memory usage (`free -h`) as a quick observability snapshot.

---

## 3. How It's Deployed & Wired Together

### Playbook Execution Flow

```
ansible-playbook -i inventory.ini playbooks/<name>.yml
```

Each playbook is idempotent — safe to re-run. Use `--check --diff` for dry runs.

### Key Playbooks & Their Targets

| Playbook | Target Host(s) | What It Does |
|---|---|---|
| `appliance.yml` | `appliance` | Alpine baseline config |
| `pihole.yml` | `pihole` | Pi-hole + Docker + DNS |
| `harden-tailscale-router.yml` | `pihole` | Tailscale subnet routing |
| `otterwiki.yml` | OtterWiki node | Wiki container deploy |
| `deploy_raphael_train_z170n.yml` | `z170n` | Piper TTS training stack |
| `cluster-health.yml` | `all` | Uptime/disk/memory check |

### Data Flow: OtterWiki → RAG

1. Wiki pages are edited and committed to OtterWiki's Git-backed storage at `/opt/otterwiki/app-data/`.
2. On every commit, `sync_rag` ingests the content and syncs vectors to **Qdrant** (vector database).
3. Deleted document paths are sent during incremental sync to keep the index clean.
4. The AI assistant queries Qdrant via `rag_search` for retrieval-augmented generation.

### Migration Pattern (OtterWiki)

When moving OtterWiki to a new node:
1. Stop the container: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Rsync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify with `--check --diff`, then apply and confirm `http://wiki.home` loads

### Recent Hardening Changes

- **2-stage stall abort** in watchdog and ticket system with ticket deduplication and max-seq IDs.
- **Secret redaction** added to prevent credential leakage in logs.
- **4-phase state machine** extracted in harness: PLAN → VALIDATE → EXECUTE → UPDATE_STATE.
- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS` to prevent unauthorized mutations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | Entire homelab is defined in Git-tracked Ansible playbooks — no manual server config |
| **DNS** | Domain Name System | Pi-hole intercepts all DNS queries to block ads/trackers network-wide |
| **VPN** | Virtual Private Network | Tailscale creates an encrypted mesh VPN connecting all nodes |
| **TTS** | Text-to-Speech | Piper pipeline trains custom voice models on z170n's GPU |
| **RAG** | Retrieval-Augmented Generation | Wiki content is vectorized into Qdrant so the AI can search and cite it |
| **VRAM** | Video RAM | Training pauses llama-server to free GPU memory for Piper training |
| **sysctl** | System Control | Kernel parameters (IP

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:28 AM EST.*
