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
| **Sandbox** | `sandbox` (`192.168.1.99`) | Experimentation & testing |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose cluster worker |

### Hardware Specs (Probed)

| Hostname | CPU | RAM | GPU; Storage |
| :--- | :--- | :--- | :--- |
| `ai-master` | i5-8500T 6c/6t | 16 GB DDR4 | UHD 630 (iGPU); 238 GB NVMe |
| `orin-nano` | Cortex-A78AE 8c | — | Orin nvgpu; 466 GB NVMe |
| `maynard-Z170N` | i7-6700K 4c/8t | 16 GB DDR4 | GTX 1080 Ti 11 GB; 2 TB NVMe + 3×1.8 TB HDD |
| `agx-orin` | Cortex-A78AE 12c | — | Orin nvgpu; 119 GB NVMe + 59 GB eMMC |
| `pihole` | Cortex-A72 4c | — | —; 30 GB eMMC |
| `infra-pi-01` | 4c @ 1.5 GHz | — | —; — |
| `appliance` | 4c @ 1.5 GHz | — | —; — |
| `sandbox` | Cortex-A72 4c | — | —; 7.4 GB eMMC |
| `worker-01` | 4c @ 1.5 GHz | — | —; — |

### Services & Ports (from `profile_infra.yaml`)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

### Ansible Groups (`inventory.ini`)

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS & infra services |
| `[appliances]` | `appliance`, `sandbox`, `alpine-mba` | Edge/experiment nodes |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU & AI workloads |
| `[workers]` | `worker-01` | General-purpose workers |

## Deployment & Wiring

### Discovery & Probing Pipeline

1. **`discover_nodes`** — Scans the network (via MAC addresses listed in `inventory.ini`) and writes `inventory.json`.
2. **`hardware_inventory.py`** — Reads `inventory.json`, SSHes into each node, collects CPU/memory/storage/NIC/PCI data, and writes per-host YAML files (e.g., `agx-orin.yaml`). Each file includes a `probed_utc` timestamp.
3. **`telemetry_payload.py`** — Aggregates per-host YAML files into a unified JSON payload for the dashboard. Each node entry includes `role_badge`, `hardware_status`, `service_status`, `headline_metric`, `bars`, `specs`, `hw_specs`, and `services`.

### Drift Detection

`profile_infra.yaml` compares three states per node:

- **Defined** — Operator-authored intent (authoritative).
- **Detected** — Machine-observed reality (read-only, refreshed by discovery).
- **Future** — Planned work (excluded from drift calculations).

When `defined` and `detected` diverge, drift is flagged. Currently all registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`) report `drift: none`.

### IP Address Resolution

IPs in `profile_infra.yaml` use `${INVENTORY.<hostname>.ip}` variable references that resolve from `inventory.json` at runtime. This means a single IP change in `inventory.json` propagates everywhere. The `inventory.ini` file also tracks `target_ip` and `mac` per host for Ansible connectivity and Wake-on-LAN (`wol=true` on `z170n` and `thinkpad-p53`).

### SSH & Connectivity

All hosts use `ansible_user=maynard` with a shared private key (`ansible_ssh

---
*Curated by Raphael from Git + RAG on 2026-12-23 03:43 PM EST.*
