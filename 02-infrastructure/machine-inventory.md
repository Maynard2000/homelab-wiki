# Master Hardware & Machine Inventory (Connected, Offline & Auto-Discovered)

## Purpose & Architecture

This page is the single source of truth for every physical machine in the homelab. It consolidates hardware specs, network addresses, assigned roles, and running services into one reference. The inventory is maintained across three layers:

- **`inventory.ini`** — Ansible host definitions grouped by function (control, infra, appliances, compute, workers).
- **`inventory.json`** — Machine-readable snapshot consumed by `profile_infra.yaml` and the Raphael control plane.
- **`profile_infra.yaml`** — Operator-authored intent with three-state semantics: **defined** (what you want), **detected** (what's actually running), and **future** (planned). Drift is calculated by comparing defined vs. detected.

Each node is probed periodically by `hardware_inventory.py`, which writes per-host YAML files (e.g., `ai-master.yaml`, `orin-nano.yaml`) containing CPU, memory, storage, NIC, and PCI device data. The telemetry layer (`telemetry_payload.py`) reads these files and renders live status for the dashboard, including role badges, hardware status, service status, and headline metrics (Online / Offline / Tap Scan Nodes).

Addresses in `profile_infra.yaml` use variable references like `${INVENTORY.agx-orin.ip}` that resolve dynamically from `inventory.json`, so IP changes only need updating in one place.

## Configuration & Components

### Node Roles & Responsibilities

| Node / Role Slot | Hostname (`IP`) | Primary Responsibilities |
|:---|:---|:---|
| **Control Plane** | `ai-master` (`192.168.1.102`) | Raphael control plane (`raphael-web`), Ansible controller |
| **Sensory & RAG Hub** | `orin-nano` (`192.168.1.116`) | Triage router, STT/TTS, Qdrant, NFS |
| **Tier-1 Fast Tactician** | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Bare-metal GPU inference (`llama-server`) for fast code & ops tasks |
| **Tier-2 Deep Strategist** | `agx-orin` (`192.168.1.128`) | High-context deep reasoning (`llama-server`), Qdrant/RAG mirror, vision/ML offload |
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Network-wide DNS sinkhole |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Supporting infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Experimental / disposable environment |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose cluster worker |

### Hardware Specs at a Glance

| Hostname | CPU | RAM | GPU; Storage |
| :--- | :--- | :--- | :--- |
| `ai-master` | i5-8500T 6c/6t | 16 GB DDR4 | UHD 630 (iGPU); 256 GB NVMe |
| `maynard-Z170N` | i7-6700K 4c/8t | 16 GB DDR4 | GTX 1080 Ti 11 GB; 2 TB NVMe + 3×1.8 TB HDD |
| `orin-nano` | Cortex-A78AE 8c | 8 GB | Orin nvgpu; 466 GB NVMe |
| `agx-orin` | Cortex-A78AE 12c | 32 GB | Orin nvgpu; 128 GB NVMe |
| `pihole` | Cortex-A72 4c | 4 GB | —; 30 GB eMMC |
| `appliance` | Cortex-A72 4c | 4 GB | —; — |
| `sandbox` | Cortex-A72 4c | 4 GB | —; 7.4 GB eMMC |
| `infra-pi-01` | Cortex-A72 4c | 4 GB | —; — |
| `worker-01` | Cortex-A72 4c | 4 GB | —; — |

### Services & Ports (Active Nodes)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

### Drift Status

`profile_infra.yaml` tracks drift per node. As of the latest snapshot, all registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`) report **drift: none** — defined roles match detected roles. Future roles (e.g., `vision-inference` on `agx-orin`, `code-scout` on `maynard-Z170N`) are excluded from drift calculations.

## Deployment & Wiring

### Ansible Inventory Groups

`inventory.ini` organizes hosts into five groups:

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/edge AI; WOL on `z170n` & `thinkpad-p53` |
| `[workers]` | `worker-01` | General worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN (`wol=true`) is enabled for `z170n` and `thinkpad-p53`.

### Hardware Discovery Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live addresses and specs.
2. **`hardware_inventory.py`** — Probes each node via SSH, collects CPU/memory/storage/NIC/PCI data, writes per-host YAML (e.g., `agx-orin.yaml`).
3. **`telemetry_payload.py`** — Reads YAML files + `inventory.json`, renders dashboard JSON with role badges, hardware status, service status, and headline metrics.

### Address Resolution

`profile_infra.yaml` never hardcodes IPs. All addresses use `${INVENTORY.<hostname>.ip}` variable references that resolve from `inventory.json`. This means a DHCP lease change or static IP reassignment only requires updating `inventory.json` — every downstream consumer picks up the change automatically.

### Systemd Units

Key services run as systemd units: `llama-server.service` (port 8080 on both inference nodes), `raphael-rag.service` (port 8002), and `qdrant.service` (port 6333). All are set to `enabled` state, ensuring they start on boot.

## Learning Corner: Acronyms (TLAs

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:43 AM EST.*
