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

- Writes `net.ipv4.ip_forward` and `net.ipv6.conf.all.forwarding` to `/etc/sysctl.d/99-tailscale.conf` so the kernel forwards packets between the Tailscale mesh and the LAN (`192.168.1.0/24`).
- Creates a systemd drop-in at `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` that enforces `--advertise-routes` on every `tailscaled` start, ensuring the node always advertises the LAN subnet to the tailnet.

### Alpine Appliance
The `appliance.yml` playbook provisions a minimal Alpine Linux edge node. It installs a curated package set (dnsmasq, iptables, openssh, python3, git, curl, openssl, py3-pip, py3-virtualenv, and filesystem tools), configures passwordless sudo for the `maynard` user and `wheel` group, and enables essential OpenRC services (`sshd`, `acpid`, `syslog`). This node acts as a lightweight network utility box—DNS caching via dnsmasq, firewall rules via iptables, and a secure remote-access point.

### z170n — LLM Inference & Piper Voice Training
The `deploy_raphael_train_z170n.yml` playbook sets up the full Piper voice-model training pipeline on the GPU workstation:

- **System dependencies:** ffmpeg, espeak-ng, libsndfile, build-essential, python3-venv, git, curl.
- **Python ML stack** (in `/opt/raphael-train/.venv`): numpy, scipy, soundfile, librosa, demucs, speechbrain, faster-whisper, pytorch-lightning, onnxruntime.
- **Piper source** cloned from `github.com/rhasspy/piper` into `/opt/raphael-train/piper`, with `piper-train` installed in editable mode and the `monotonic_align` Cython extension compiled.
- **Base checkpoint:** downloads the `en_US-amy-medium` checkpoint (epoch 1999, step 164000) from Hugging Face for transfer learning.
- **Training runner:** a `run_training.sh` wrapper that pauses `llama-server` during training to free GPU VRAM, then resumes it afterward.

### OtterWiki
A self-hosted wiki deployed via Docker Compose at `/opt/otterwiki/`. Application data lives in `/opt/otterwiki/app-data/`. OtterWiki content is synced into the RAG pipeline on every commit (see `sync_rag` automation), making wiki pages searchable by the AI assistant. Migration between nodes is documented in `migrate-otterwiki.md`: stop the container, rsync app-data with `--numeric-ids`, update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify `http://wiki.home`.

### Cluster Health
The `cluster-health.yml` playbook runs against **all hosts** and collects uptime, disk usage (`df -h`), and memory usage (`free -h`), printing results via `debug` tasks. This provides a quick, zero-dependency observability snapshot across the entire fleet.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

1. **Inventory & Hardware Profiles:** `inventory.ini` maps hostnames to IP addresses. Hardware profiles under `hardware/` describe CPU, GPU, and disk topology per node.
2. **Playbook Execution:** Run `ansible-playbook -i ~/homelab-iac/inventory.ini playbooks/<name>.yml`. Use `--check --diff` for dry-run validation before applying.
3. **Idempotency:** Every task uses `state: present`, `creates:` guards, or `changed_when: false` so re-runs are safe and fast.

### Key Playbook-to-Service Mapping

| Playbook | Target | What It Configures |
|---|---|---|
| `pihole.yml` | pihole | Pi-hole v6, Docker Compose stack |
| `harden-tailscale-router.yml` | pihole | sysctl forwarding, systemd drop-in |
| `appliance.yml` | appliance | Alpine packages, sudo, OpenRC services |
| `deploy_raphael_train_z170n.yml` | z170n | Piper training pipeline, ML venv |
| `otterwiki.yml` | otterwiki node | OtterWiki Docker Compose |
| `cluster-health.yml` | all | Uptime, disk, memory check |

### Data Flows

- **DNS:** All LAN devices point to the Pi-hole node for DNS. Tailscale subnet routing lets remote devices reach LAN services (including `wiki.home`) through the tailnet.
- **RAG Sync:** On every Git commit, `sync_rag` ingests OtterWiki content and syncs vectors to Qdrant, keeping the AI assistant's knowledge base current. Deleted document paths are sent during incremental sync to keep the index clean.
- **GPU Arbitration:** The training runner on z170n pauses `llama-server` before training and resumes it after, preventing VRAM contention on the single GTX 1080 Ti.

### Recent Hardening (from commits)

- **Watchdog & Tickets:** 2-stage stall abort, ticket deduplication, max-sequence IDs, and secret redaction prevent runaway processes and credential leaks.
- **Harness State Machine:** The AI harness now uses a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) for safer, auditable tool execution.
- **Tool Safety Invariant:** `TOOL SAFETY INVARIANT` is synced with `harness_policy.MUTATING_TOOLS` to ensure destructive operations are gated.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:00 AM EST.*
