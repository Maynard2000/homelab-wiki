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
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Network-wide DNS sinkhole and ad blocking |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Supporting infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Isolated testing and experimentation |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose cluster worker |

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T 6C/6T @ 2.1 GHz | 16 GB DDR4 · 238 GB NVMe | Intel UHD 630 (iGPU) |
| `orin-nano` | Cortex-A78AE 8C @ 1.98 GHz | 466 GB NVMe | Orin (nvgpu) |
| `maynard-Z170N` | i7-6700K 8T/4C @ 4.0 GHz | 16 GB DDR4 · 3.6 TB HDD + 1.8 TB NVMe | GTX 1080 Ti 11 GB |
| `agx-orin` | Cortex-A78AE 12C @ 2.2 GHz | 59 GB eMMC + 119 GB NVMe | Orin (nvgpu) |
| `pihole` | Cortex-A72 4C @ 1.5 GHz | 30 GB eMMC | — |
| `appliance` | 4C @ 1.5 GHz (Pi 4B) | — | — |
| `sandbox` | Cortex-A72 4C @ 1.8 GHz | 7.4 GB eMMC | — |
| `infra-pi-01` | 4C @ 1.5 GHz (Pi 4B) | — | — |
| `worker-01` | 4C @ 1.5 GHz (Pi 4B) | — | — |

### Services & Ports

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

### Ansible Groups (`inventory.ini`)

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | Local connection, Ansible controller |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Isolated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/accelerated nodes |
| `[workers]` | `worker-01` | General-purpose worker |

## Deployment & Wiring

### Discovery & Probing

`hardware_inventory.py` iterates all nodes listed in `inventory.json`, SSHes into each host, and collects CPU topology, memory slots, block devices, NIC state, and PCI devices. Output is written as per-host YAML files (e.g., `agx-orin.yaml`, `orin-nano.yaml`) with a `probed_utc` timestamp. The script requires `inventory.json` to exist — run `discover_nodes` first if it's missing.

### Telemetry Pipeline

`telemetry_payload.py` reads the probed YAML files and `inventory.json` to produce a structured JSON payload for the dashboard. Each node entry includes:

- **`role_badge`** — derived from metadata or defaults to "CONTROL PLANE" / "WORKER"
- **`hardware_status`** and **`service_status`** — live health indicators
- **`headline_metric`** — pills summarizing state (Online, Offline, or "Tap Scan Nodes" if not yet probed)
- **`bars`**, **`specs`**, **`hw_specs`**, **`services`** — detailed breakdowns

### Drift Detection

`profile_infra.yaml` compares `roles.defined` vs. `roles.detected` and `services.defined` vs. `services.detected` for each node. The `status.drift` field reports `none` when they match. Future-state entries are excluded from drift calculations, allowing planned work without false positives.

### Wake-on-LAN

Nodes `z170n` and `thinkpad-p53` have `wol=true` set in `inventory.ini`, enabling Ansible to send magic packets to power them on when needed.

### SSH

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:58 PM EST.*
