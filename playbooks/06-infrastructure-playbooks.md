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

- Writes `net.ipv4.ip_forward=1` and `net.ipv6.conf.all.forwarding=1` into `/etc/sysctl.d/99-tailscale.conf` so the kernel routes packets between the Tailscale mesh and the LAN (`192.168.1.0/24`).
- Creates a systemd drop-in at `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` that appends `--advertise-routes` to every `tailscaled` start, ensuring subnet routes survive reboots without manual intervention.

### Alpine Appliance
A minimal edge node configured by `appliance.yml`. Installs a curated package set (`dnsmasq`, `iptables`, `openssh`, `python3`, `git`, `curl`, `openssl`, `py3-pip`) via `apk`. Grants passwordless sudo to user `maynard` and the `wheel` group. Enables and starts core OpenRC services: `sshd`, `acpid`, and `syslog`.

### z170n — Piper Voice Training Pipeline
The playbook `deploy_raphael_train_z170n.yml` deploys a full voice-model training environment on the GPU node:

- **System deps:** `ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`, `python3-venv`.
- **Python venv** at `/opt/raphael-train/.venv` with ML stack: `numpy`, `scipy`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`.
- **Piper repo** cloned to `/opt/raphael-train/piper`; `piper-train` installed editable with a custom `monotonic_align` Cython extension.
- **Base checkpoint** (`en_US-amy-medium`) downloaded for transfer learning.
- **Training wrapper** (`run_training.sh`) that pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### OtterWiki
A self-hosted wiki running via Docker Compose at `/opt/otterwiki/docker-compose.yml`. Application data lives in `/opt/otterwiki/app-data/`. OtterWiki content is synced into the RAG pipeline on every commit (see recent commit `aafa184`), making wiki pages searchable by the AI assistant.

### Cluster Health
The playbook `cluster-health.yml` runs against `hosts: all` and collects uptime (`uptime`), disk usage (`df -h`), and memory usage (`free -h`), printing results via `debug` tasks. This provides a quick, zero-dependency observability snapshot across every node.

---

## 3. How It Is Deployed & Wired Together

### Ansible Inventory & Hardware Profiles
`inventory.ini` maps hostnames to IP addresses. Hardware profiles under `hardware/` (e.g., `appliance.yaml`, `maynard-z170n-gaming-5.yaml`) describe node capabilities. Playbooks reference these profiles to conditionally install or skip tasks.

### Key Playbooks & Execution

| Playbook | Target | What It Does |
|---|---|---|
| `appliance.yml` | `appliance` | Alpine baseline setup |
| `pihole.yml` | `pihole` | Pi-hole + Docker stack |
| `harden-tailscale-router.yml` | `pihole` | Subnet routing persistence |
| `deploy_raphael_train_z170n.yml` | `z170n` | Piper voice training env |
| `otterwiki.yml` | OtterWiki node | Wiki container deploy |
| `cluster-health.yml` | `all` | Uptime/disk/memory check |

### Data Flow: RAG Sync
Recent commits show the RAG pipeline is tightly integrated:

- **OtterWiki → RAG:** Every commit triggers `sync_rag` and `sync Qdrant` (commit `aafa184`), keeping the vector database current with wiki content.
- **Incremental sync:** Deleted document paths are sent during `sync_rag` (commit `dfe0085`), ensuring stale entries are pruned from the vector store.
- **Inline search:** When verified lessons match, `rag_search` runs inline (commit `c3af6f0`), reducing latency for common queries.

### OtterWiki Migration Runbook
The runbook `migrate-otterwiki.md` documents a four-step migration:

1. Stop the container: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`; verify with `--check --diff`
4. Confirm `http://wiki.home` loads, then clean up old host

### Recent Hardening & Harness Changes
Recent commits reflect ongoing security and reliability work:

- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS` (commit `f29edaa`).
- **Watchdog hardening:** 2-stage stall abort, ticket deduplication, max-sequence IDs, and secret redaction (commit `dac8ccd`).
- **Harness refactor:** 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) extracted for clarity and testability (commit `3b90bcc`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | All node configs live in Git-managed Ansible playbooks—no manual SSH changes |
| **DNS** | Domain Name System | Pi-hole intercepts DNS to block ads/trackers network-wide |
| **VPN** | Virtual Private Network | Tailscale creates

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:31 PM EST.*
