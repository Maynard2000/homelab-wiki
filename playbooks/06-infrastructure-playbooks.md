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
The playbook `harden-tailscale-router.yml` persists Tailscale subnet routing on the Pi-hole node. It writes a systemd drop-in at `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` so that every `tailscaled` start re-enforces route advertisement for the LAN subnet `192.168.1.0/24`. It also sets `net.ipv4.ip_forward` and `net.ipv6.conf.all.forwarding` to `1` via sysctl, ensuring the node can route traffic between the Tailscale mesh and the local network.

### Alpine Appliance
A minimal edge node configured via `appliance.yml`. Installs a curated package set (dnsmasq, iptables, openssh, python3, git, curl, openssl, py3-pip) using `community.general.apk`. Configures passwordless sudo for the `maynard` user and the `wheel` group. Enables and starts essential OpenRC services: `sshd`, `acpid`, and `syslog`.

### z170n — Piper Voice Training Pipeline
Deployed via `deploy_raphael_train_z170n.yml`. Installs system audio/build dependencies (ffmpeg, espeak-ng, libsndfile, build-essential), clones the Piper repository from GitHub, and creates an isolated Python virtualenv at `/opt/raphael-train/.venv` with the full ML/audio stack (numpy, scipy, librosa, demucs, speechbrain, faster-whisper, pytorch-lightning, onnxruntime). Downloads a base `en_US-amy-medium` checkpoint for transfer learning. A background runner script (`run_training.sh`) pauses `llama-server` during training to free GPU memory, then resumes it afterward.

### OtterWiki
A self-hosted wiki running via Docker Compose at `/opt/otterwiki/docker-compose.yml`, with persistent data in `/opt/otterwiki/app-data/`. Recent commits added OtterWiki to `sync_rag` and sync Qdrant on every commit, making wiki content searchable via the RAG pipeline.

### Cluster Health
The `cluster-health.yml` playbook runs against all hosts. It checks system uptime, disk usage (`df -h`), and memory usage (`free -h`), displaying results via `debug` output. This provides a quick observability snapshot across the entire fleet.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbook Structure

All playbooks live under `~/homelab-iac/playbooks/` and are invoked with:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini playbooks/<name>.yml
```

Key playbooks and their targets:

| Playbook | Target Host(s) | What It Does |
|---|---|---|
| `pihole.yml` | `pihole` | Installs Pi-hole v6, Docker, companion stack |
| `appliance.yml` | `appliance` | Configures Alpine edge node packages & services |
| `harden-tailscale-router.yml` | `pihole` | Persists Tailscale subnet routing & sysctl |
| `deploy_raphael_train_z170n.yml` | `z170n` | Deploys Piper voice training pipeline |
| `otterwiki.yml` | OtterWiki node | Deploys OtterWiki via Docker Compose |
| `cluster-health.yml` | `all` | Uptime, disk, memory health check |

### Data Flow: OtterWiki → RAG

Recent commits (`aafa184`, `dfe0085`) wired OtterWiki into the RAG sync pipeline:

1. **OtterWiki content** is stored in `/opt/otterwiki/app-data/`.
2. **`sync_rag`** now includes OtterWiki as a source and sends deleted document paths during incremental syncs.
3. **Qdrant** (vector database) is synced on every commit, keeping embeddings current.

### Migration Runbook

The `migrate-otterwiki.md` runbook documents a four-step process: stop the container, rsync app-data with `--numeric-ids` to preserve UIDs, update `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`, then verify `http://wiki.home` loads correctly.

### Recent Hardening & Refactors

- **Watchdog & Tickets** (`dac8ccd`): 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction.
- **Harness State Machine** (`3b90bcc`): Refactored into a 4-phase state machine: PLAN → VALIDATE → EXECUTE → UPDATE_STATE.
- **Tool Safety Invariant** (`f29edaa`): Synced `TOOL SAFETY INVARIANT` prompt with `harness_policy.MUTATING_TOOLS`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is defined in Git-managed Ansible playbooks — no manual server config. |
| **DNS** | Domain Name System | Pi-hole intercepts DNS queries to block ads/trackers network-wide. |
| **VPN** | Virtual Private Network | Tailscale creates an encrypted mesh VPN connecting all nodes. |
| **ML** | Machine Learning | The z170n runs ML training pipelines (Piper voice model). |
| **LLM** | Large Language Model | `llama-server` runs local LLM inference on the z170n GPU. |
| **RAG** | Retrieval-Augmented Generation | Wiki and doc content is embedded into Qdrant so the LLM can retrieve context. |
| **UID** | User Identifier | OtterWiki migration preserves container UIDs via `rsync --numeric-ids`. |
| **sysctl** | System Control | Kernel parameters (IP forwarding) are persisted via `/etc/sysctl.d/` files. |
| **FTL** | Fast Telemetry Layer | Pi

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:25 PM EST.*
