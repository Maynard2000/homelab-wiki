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
| **Control Plane** | `ai-master` (`192.168.1.102`) | Raphael control plane (`raphael-web`), Ansible controller (`~/homelab-iac`) |
| **Sensory & RAG Hub** | `orin-nano` (`192.168.1.116`) | Triage router (`raphael-router`), STT/TTS, Qdrant + `raphael-rag`, OtterWiki, NFS |
| **Tier-1 Fast Tactician** | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Bare-metal GPU inference (`llama-server`) for fast code & ops tasks |
| **Tier-2 Deep Strategist** | `agx-orin` (`192.168.1.128`) | High-context deep reasoning (`llama-server`), Qdrant/RAG mirror, vision/ML offload |
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Pi-hole DNS sinkhole |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Isolated testing environment |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose worker node |

### Hardware Specs (Probed)

| Hostname | CPU | RAM | GPU; Storage |
| :--- | :--- | :--- | :--- |
| `ai-master` | i5-8500T 6c/6t | 32 GB DDR4 | UHD 630 (iGPU); 256 GB NVMe |
| `maynard-Z170N` | i7-6700K 4c/8t | 16 GB DDR4 | GTX 1080 Ti 11 GB; 2 TB NVMe + 3×1.8 TB HDD |
| `orin-nano` | Cortex-A78AE 8c | 8 GB (soldered) | Orin nvgpu; 466 GB NVMe |
| `agx-orin` | Cortex-A78AE 12c | 32 GB (soldered) | Orin nvgpu; 128 GB NVMe + 64 GB eMMC |
| `pihole` | Cortex-A72 4c | 4 GB | —; 32 GB µSD |
| `infra-pi-01` | Cortex-A72 4c | 4 GB | —; µSD |
| `appliance` | Cortex-A72 4c | 4 GB | —; µSD |
| `sandbox` | Cortex-A72 4c | 4 GB | —; 8 GB µSD |
| `worker-01` | Cortex-A72 4c | 4 GB | —; µSD |

### Services & Ports (Defined)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

### Drift Status

All registered nodes currently report **drift: none** — defined roles match detected roles. Future roles (e.g., `vision-inference` and `ml-offload` on `agx-orin`, `code-scout` on `maynard-Z170N`) are excluded from drift calculations.

## Deployment & Wiring

### Ansible Inventory Groups

`inventory.ini` organizes hosts into five groups:

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Isolated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/edge AI; WOL on `z170n` & `thinkpad-p53` |
| `[workers]` | `worker-01` | General worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN (`wol=true`) is enabled for `z170n` and `thinkpad-p53`.

### Hardware Discovery Pipeline

1. **`discover_nodes`** — scans the network (via MAC addresses in `inventory.ini`) and writes `inventory.json`.
2. **`hardware_inventory.py`** — SSHes into each node, collects CPU/memory/storage/NIC/PCI data, writes per-host YAML (e.g., `agx-orin.yaml`).
3. **`telemetry_payload.py`** — reads YAML files + `inventory.json`, renders dashboard JSON with role badges, hardware status, service status, and headline metrics.

### IP Address Reconciliation

IPs in `inventory.ini` (static config) may differ from probed IPs in per-host YAML files. The authoritative runtime address is resolved via `inventory.json` and referenced in `profile_infra.yaml` using `${INVENTORY.<host>.ip}` variables. Current probed addresses:

| Hostname | `inventory.ini` IP | Probed IP |
|:---|:---|:---|
| `ai-master` | 192.168.1.20 | 192.168.1.102 |
| `orin-nano` | 192

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:27 PM EST.*
