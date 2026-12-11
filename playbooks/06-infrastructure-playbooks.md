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
- Creates a systemd drop-in at `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` to enforce route advertisement on every `tailscaled` start
- Advertises the LAN subnet `192.168.1.0/24` so Tailscale devices can reach local services

### Alpine Appliance
A minimal edge node configured via `appliance.yml`. Installs baseline packages (`dnsmasq`, `iptables`, `openssh`, `python3`, `git`, `curl`, `openssl`, `sudo`) using `community.general.apk`. Configures passwordless sudo for user `maynard` and the `wheel` group. Enables essential OpenRC services: `sshd`, `acpid`, `syslog`.

### z170n — Piper Voice Training Pipeline
Deployed via `deploy_raphael_train_z170n.yml`. Sets up a full ML training environment at `/opt/raphael-train/`:
- **System deps**: `ffmpeg`, `espeak-ng`, `libsndfile1`, `python3-venv`, `build-essential`
- **Python venv** at `/opt/raphael-train/.venv` with: `numpy`, `scipy`, `soundfile`, `librosa`, `demucs`, `speechbrain`, `faster-whisper`, `pytorch-lightning`, `onnxruntime`
- **Piper repo** cloned from `github.com/rhasspy/piper.git` into `/opt/raphael-train/piper`
- **Base checkpoint**: `en_US-amy-medium` downloaded for transfer learning
- **Runner script** (`run_training.sh`) that pauses `llama-server` during training to free GPU memory

### OtterWiki
A self-hosted wiki running via Docker Compose at `/opt/otterwiki/docker-compose.yml`. Application data lives in `/opt/otterwiki/app-data/`. OtterWiki content is synced into the RAG pipeline on every commit (see `sync_rag` automation). Migration between nodes uses `rsync -aHAX --numeric-ids` to preserve container UIDs.

### Cluster Health
The `cluster-health.yml` playbook runs against all hosts (`hosts: all`). It checks system uptime, disk usage (`df -h`), and memory usage (`free -h`), displaying results via `debug` output. This provides a quick baseline observability snapshot across the entire fleet.

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

1. **Inventory**: `inventory.ini` maps hostnames to IPs and groups
2. **Hardware profiles**: `hardware/*.yaml` describe node capabilities
3. **Playbooks**: Targeted YAML files in `~/homelab-iac/playbooks/` (e.g., `pihole.yml`, `otterwiki.yml`, `appliance.yml`)
4. **Dry-run verification**: `ansible-playbook -i inventory.ini playbook.yml --check --diff`
5. **Apply**: Remove `--check` to execute idempotently

### Key Playbook Files

| Playbook | Target | Function |
|---|---|---|
| `pihole.yml` | pihole | DNS sinkhole + Docker stack |
| `otterwiki.yml` | otterwiki node | Wiki container deployment |
| `appliance.yml` | appliance | Alpine edge node baseline |
| `harden-tailscale-router.yml` | pihole | Subnet routing persistence |
| `deploy_raphael_train_z170n.yml` | z170n | ML training environment |
| `cluster-health.yml` | all | Fleet observability check |

### Data Flows

- **OtterWiki → RAG**: On every Git commit, `sync_rag` ingests OtterWiki pages into Qdrant vector store
- **z170n GPU sharing**: `run_training.sh` pauses `llama-server` during Piper training, then resumes it afterward
- **Tailscale → LAN**: Pi-hole advertises `192.168.1.0/24` routes, allowing remote Tailscale clients to reach local services
- **Appliance → Network**: `dnsmasq` + `iptables` provide lightweight DNS/DHCP and firewall rules at the edge

### systemd & Service Management

- **Pi-hole**: `pihole-FTL` runs as a systemd service; `tailscaled` has a drop-in override for route advertisement
- **Appliance**: OpenRC manages `sshd`, `acpid`, `syslog` (Alpine uses OpenRC, not systemd)
- **z170n**: Training runs via shell scripts; `llama-server` managed separately

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | Entire homelab is declarative YAML in Git — no manual SSH config |
| **DNS** | Domain Name System | Pi-hole filters DNS queries network-wide |
| **VPN** | Virtual Private Network | Tailscale creates encrypted mesh between nodes |
| **ML** | Machine Learning | Piper pipeline trains voice models on z170n |
| **RAG** | Retrieval-Augmented Generation | OtterWiki content is vectorized and searchable by LLMs |
| **GPU** | Graphics Processing Unit | GTX 1080 Ti handles both inference and training |
| **DHCP** | Dynamic Host Configuration Protocol | dnsmasq on appliance can assign IPs to devices |
| **FTL** | FTLDNS (Pi-hole's DNS engine) | The core daemon doing DNS filtering in Pi-hole v6 |
| **sysctl** | System Control kernel parameters | Used to enable IP forwarding for Tailscale routing |
| **ven

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:00 PM EST.*
