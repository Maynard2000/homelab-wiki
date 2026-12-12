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
The playbook `harden-tailscale-router.yml` persists Tailscale subnet routing on the Pi-hole node. It writes a systemd drop-in at `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` that forces `--advertise-routes=192.168.1.0/24` on every `tailscaled` start. It also sets `net.ipv4.ip_forward` and `net.ipv6.conf.all.forwarding` to `1` via sysctl so the Pi-hole can route LAN traffic for remote Tailscale clients.

### Alpine Appliance
A minimal edge node configured by `appliance.yml`. Installs `dnsmasq` (lightweight DNS/DHCP), `iptables` (firewall), `openssh`, `python3`, `git`, and `sudo`. Grants passwordless sudo to user `maynard` and the `wheel` group. Enables OpenRC services: `sshd`, `acpid`, and `syslog`.

### z170n — LLM Inference & Piper Voice Training
The GPU node runs `llama-server` for local LLM inference. The playbook `deploy_raphael_train_z170n.yml` deploys a full Piper voice-model training pipeline:

- **System deps**: `ffmpeg`, `espeak-ng`, `libsndfile1`, `build-essential`
- **Python venv** at `/opt/raphael-train/.venv` with `numpy`, `scipy`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`
- **Piper repo** cloned to `/opt/raphael-train/piper` with `piper-train` installed and the `monotonic_align` Cython extension built
- **Base checkpoint**: `en_US-amy-medium` downloaded for transfer learning
- **Training wrapper** (`run_training.sh`) that pauses `llama-server` during training to free GPU VRAM, then resumes it afterward

### OtterWiki
A self-hosted wiki running via Docker Compose at `/opt/otterwiki/docker-compose.yml`. Application data lives in `/opt/otterwiki/app-data/`. OtterWiki content is synced into the RAG pipeline on every commit (`sync_rag`), making wiki pages searchable by the AI assistant.

### Cluster Health
The playbook `cluster-health.yml` runs against all hosts. It checks system uptime (`uptime`), disk usage (`df -h`), and memory usage (`free -h`), displaying results via `debug` output. This provides a quick baseline observability snapshot across the entire fleet.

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
| `pihole.yml` | `pihole` | Installs Pi-hole v6, Docker, companion containers |
| `appliance.yml` | `appliance` | Configures Alpine edge node with dnsmasq, iptables |
| `otterwiki.yml` | OtterWiki node | Deploys OtterWiki via Docker Compose |
| `deploy_raphael_train_z170n.yml` | `z170n` | Full Piper training pipeline on GPU node |
| `harden-tailscale-router.yml` | `pihole` | Persists Tailscale subnet routing + sysctl |
| `cluster-health.yml` | `all` | Uptime, disk, memory health check |

### Data Flow: OtterWiki → RAG

1. Wiki content is edited and committed to the OtterWiki Git repo.
2. On every commit, `sync_rag` runs and includes OtterWiki pages.
3. Deleted document paths are sent during incremental sync to keep the vector store clean.
4. Qdrant (vector database) is synced on every commit to stay current.

### OtterWiki Migration Procedure

When migrating OtterWiki to a new node:

1. **Stop** the container on the source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync** data with `rsync -aHAX --numeric-ids` to preserve container UIDs/GIDs
3. **Update** `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`
4. **Verify** with `--check --diff` dry run, then apply and confirm `http://wiki.home` loads correctly

### GPU Resource Coordination on z170n

The training wrapper script (`run_training.sh`) detects whether `llama-server` is running, pauses it before training begins, and resumes it after training completes. This prevents VRAM contention between inference and training workloads on the single GTX 1080 Ti.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is defined in Git-tracked Ansible playbooks — no manual server config |
| **DNS** | Domain Name System | Pi-hole intercepts DNS queries to block ads and trackers network-wide |
| **VPN** | Virtual Private Network | Tailscale creates an encrypted mesh VPN connecting all nodes remotely |
| **VRAM** | Video RAM | GPU memory on the z170n; llama-server and Piper training compete for it |
| **LLM** | Large Language Model | llama-server runs local LLMs for AI inference on the GPU node |
| **RAG** | Retrieval-Augmented Generation | Wiki and doc content is indexed into a vector store so the AI can search it |
| **DHCP** | Dynamic Host Configuration Protocol | dnsmasq on the Alpine appliance can assign IPs to devices on the LAN |
| **

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:45 AM EST.*
