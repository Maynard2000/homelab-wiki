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
- Creates a systemd drop-in at `/etc/systemd/system/tailscaled.service.d/advertise-routes.conf` that appends `--advertise-routes` to every `tailscaled` start, ensuring the LAN subnet is always announced to the mesh without manual intervention.

### Alpine Appliance
A minimal edge node configured by `appliance.yml`. It installs a lean package set (dnsmasq, iptables, openssh, python3, git, sudo) via `apk`, configures passwordless sudo for the `maynard` user and `wheel` group, and enables essential OpenRC services (`sshd`, `acpid`, `syslog`). This node acts as a lightweight network utility — DNS caching, firewall rules, or jump host — without the overhead of a full OS.

### z170n — LLM Inference & Piper Voice Training
The `deploy_raphael_train_z170n.yml` playbook sets up the full Piper voice-model training pipeline on the GPU node:

- **System deps**: ffmpeg, espeak-ng, libsndfile, build-essential, python3-venv.
- **Python venv** at `/opt/raphael-train/.venv` with the ML stack: PyTorch Lightning, librosa, demucs, speechbrain, faster-whisper, onnxruntime.
- **Piper repo** cloned from `github.com/rhasspy/piper` into `/opt/raphael-train/piper`, with `piper-train` installed and the `monotonic_align` Cython extension compiled.
- **Base checkpoint**: downloads `en_US-amy-medium` (epoch 1999, step 164000) for transfer learning.
- **Training wrapper** (`run_training.sh`): pauses `llama-server` during training to free GPU VRAM, then resumes it afterward — a simple but effective resource-coordination pattern.

### OtterWiki
A self-hosted wiki deployed via Docker Compose at `/opt/otterwiki/`. Application data lives in `/opt/otterwiki/app-data/`. OtterWiki content is synced into the RAG pipeline on every commit (see recent commits `aafa184` and `dfe0085`), making wiki pages searchable alongside other knowledge sources.

### Cluster Health
The `cluster-health.yml` playbook runs against **all hosts** and collects uptime, disk usage (`df -h`), and memory usage (`free -h`). It's a lightweight observability baseline — no alerting, just a quick snapshot of every node's vitals on demand.

---

## 3. How It's Deployed & Wired Together

### Playbook Structure & Execution

All playbooks live under `~/homelab-iac/playbooks/` (or the repo root for top-level playbooks like `harden-tailscale-router.yml`). They are invoked with:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/<playbook>.yml
```

Key design principles:

- **Idempotency**: every task uses `state: present`, `creates:` guards, or `changed_when: false` so re-runs are safe.
- **Hardware profiles**: stored in `hardware/` (e.g., `appliance.yaml`, `pihole.yaml`), decoupling host identity from physical specs.
- **Dry-run support**: `--check --diff` flags let you preview changes before applying.

### Data Flow: OtterWiki → RAG

1. Wiki content is edited and committed to Git.
2. A post-commit hook triggers `sync_rag`, which ingests OtterWiki pages into the vector store.
3. Qdrant is synced on every commit, keeping the vector database current.
4. Deleted document paths are sent during incremental sync (`dfe0085`), preventing stale entries.

### Migration Pattern (OtterWiki)

The runbook `migrate-otterwiki.md` defines a four-step migration:

1. **Stop** the container on the source node (`docker-compose down`).
2. **Sync** data with `rsync -aHAX --numeric-ids` to preserve container UIDs.
3. **Update** Ansible inventory (`hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`).
4. **Verify** that `http://wiki.home` loads correctly, then decommission the old host.

### Recent Hardening & Refactors

Recent commits show active development on the automation harness:

- **4-phase state machine** (`3b90bcc`): the harness now follows PLAN → VALIDATE → EXECUTE → UPDATE_STATE, making automated changes safer and more auditable.
- **Watchdog & ticket improvements** (`dac8ccd`): 2-stage stall abort, ticket deduplication, max-sequence IDs, and secret redaction in logs.
- **Tool safety invariant** (`f29edaa`): the prompt's tool safety rules are synced with `harness_policy.MUTATING_TOOLS`, ensuring the AI agent never executes destructive operations outside the approved set.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is defined in Git-tracked Ansible playbooks — no manual server config. |
| **DNS** | Domain Name System | Pi-hole intercepts DNS queries to block ads and trackers network-wide. |
| **VPN** | Virtual Private Network | Tailscale creates an encrypted mesh VPN connecting all nodes. |
| **LLM** | Large Language Model | llama-server runs local LLMs

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:17 PM EST.*
