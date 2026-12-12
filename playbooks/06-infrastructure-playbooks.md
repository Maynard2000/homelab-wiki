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

- Writes `net.ipv4.ip_forward=1` and `net.ipv6.conf.all.forwarding=1` into `/etc/sysctl.d/99-tailscale.conf` so the kernel forwards packets between the Tailscale mesh and the LAN (`192.168.1.0/24`).
- Creates a systemd drop-in at `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` that appends `--advertise-routes` to every `tailscaled` start, ensuring subnet routes survive reboots without manual intervention.

### Alpine Appliance
A minimal edge node configured by `appliance.yml`. It installs a lean package set (dnsmasq, iptables, openssh, python3, git, sudo) via `apk`, grants passwordless sudo to user `maynard` and the `wheel` group, and enables core OpenRC services (`sshd`, `acpid`, `syslog`). This node acts as a lightweight network utility box—DNS caching, firewall rules, or task runner—without the overhead of a full OS.

### z170n — LLM Inference & Piper Voice Training
The heaviest node. The playbook `deploy_raphael_train_z170n.yml` deploys the **Piper voice training pipeline** on the GTX 1080 Ti:

- **System deps:** ffmpeg, espeak-ng, libsndfile, build-essential, python3-venv.
- **Python ML stack** (in `/opt/raphael-train/.venv`): numpy, scipy, soundfile, librosa, demucs, speechbrain, faster-whisper, pytorch-lightning, onnxruntime.
- **Piper repo** cloned from `github.com/rhasspy/piper` into `/opt/raphael-train/piper`, with `piper-train` installed in editable mode and the `monotonic_align` Cython extension compiled.
- **Base checkpoint:** `en_US-amy-medium` (epoch 1999, step 164000) downloaded from Hugging Face for transfer learning.
- **Training runner** (`run_training.sh`): a wrapper that pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### OtterWiki
A self-hosted wiki running via Docker Compose at `/opt/otterwiki/docker-compose.yml`, with persistent data in `/opt/otterwiki/app-data/`. Recent commits added OtterWiki to `sync_rag` and sync Qdrant on every commit, meaning wiki pages are automatically indexed into the RAG (Retrieval-Augmented Generation) knowledge base.

### Cluster Health
The `cluster-health.yml` playbook runs against **all hosts** and checks uptime, disk usage (`df -h`), and memory usage (`free -h`). It's a lightweight observability baseline—no alerting, just a quick snapshot you can run before or after changes.

---

## 3. How It's Deployed & Wired Together

### Ansible Playbook Structure

All playbooks live in `~/homelab-iac/playbooks/` and target hosts via `inventory.ini`. Key playbooks:

| Playbook | Target | What It Does |
|---|---|---|
| `otterwiki.yml` | OtterWiki node | Deploys/configures OtterWiki |
| `pihole.yml` | Pi-hole node | Installs Pi-hole, Docker stack |
| `appliance.yml` | Appliance | Alpine baseline setup |
| `deploy_raphael_train_z170n.yml` | z170n | Piper training pipeline |
| `cluster-health.yml` | All | Uptime/disk/memory check |
| `harden-tailscale-router.yml` | Pi-hole | Tailscale subnet routing |

### Data Flow: Wiki → RAG → LLM

1. **OtterWiki** stores documentation pages in `/opt/otterwiki/app-data/`.
2. **`sync_rag`** (triggered on every Git commit) indexes wiki content into **Qdrant** (vector database).
3. **`rag_search`** queries Qdrant inline when verified lessons match, feeding context to the LLM.
4. Deleted document paths are sent during incremental sync to keep the vector store clean.

### Migration Workflow (OtterWiki)

The runbook `migrate-otterwiki.md` documents the full migration path:

1. Stop container: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids` to target node
3. Update `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify with `--check --diff`, then apply
5. Confirm `http://wiki.home` loads correctly

### GPU Resource Coordination

The z170n training runner (`run_training.sh`) detects whether `llama-server` is running, pauses it during Piper training to avoid OOM (Out of Memory) on the GTX 1080 Ti's 11 GB VRAM, then restarts it afterward. This is a manual coordination pattern—no systemd dependency between the two services.

### Recent Hardening Changes

Recent commits show active development on the harness and watchdog:

- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) extracted in the harness for safer automation.
- **2-stage stall abort** in the watchdog with ticket dedup, max-seq IDs, and secret redaction.
- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS` to prevent unintended mutations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is defined in Ansible YAML + Git—no manual server config |
| **DNS** | Domain Name System | Pi-hole

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:35 PM EST.*
