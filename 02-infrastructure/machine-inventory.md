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
| `ai-master` | i5-8500T 6C @ 2.1 GHz | 16 GB DDR4 / 256 GB NVMe | Intel UHD 630 (iGPU) |
| `orin-nano` | Cortex-A78AE 8C @ 1.98 GHz | 8 GB / 466 GB NVMe | Orin nvgpu |
| `maynard-Z170N` | i7-6700K 8T @ 4.0 GHz | 16 GB DDR4 / 2 TB NVMe + 3×1.8 TB HDD | GTX 1080 Ti 11 GB |
| `agx-orin` | Cortex-A78AE 12C @ 2.2 GHz | 32 GB / 119 GB NVMe + 59 GB eMMC | Orin nvgpu |
| `pihole` | Cortex-A72 4C @ 1.5 GHz | 4 GB / 30 GB eMMC | — |
| `appliance` | 4C @ 1.5 GHz | 4 GB / — | — |
| `sandbox` | Cortex-A72 4C @ 1.8 GHz | 4 GB / 7.4 GB eMMC | — |
| `infra-pi-01` | 4C @ 1.5 GHz | 4 GB / — | — |
| `worker-01` | 4C @ 1.5 GHz | 4 GB / — | — |

### Services & Ports

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

`agx-orin` runs model `Qwen4-35B-A3B-UD-IQ4_XS`; `maynard-Z170N` runs `qwen2.5-coder-7b`. Both report **drift: none** — defined and detected states are in sync.

### Ansible Inventory Groups (`inventory.ini`)

| Group | Hosts | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/AI nodes; `wol=true` on z170n & P53 |
| `[workers]` | `worker-01` | General worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. `ansible_python_interpreter=auto_silent` is set globally.

## Deployment & Wiring

### Discovery & Probing

`hardware_inventory.py` reads `inventory.json`, SSHes into each node, and collects:

- **CPU** — architecture, core count, model, max/cur MHz
- **Memory** — slot-level detail (size, type, speed, manufacturer)
- **Block devices** — NVMe, SATA, eMMC with model, serial, size
- **NICs** — interface state, speed, [MAC](/glossary#mac), driver
- **PCI devices** — full device listing for GPU/NIC/NVMe controllers

Output is written as per-host YAML (e.g., `agx-orin.yaml`) with a `probed_utc` timestamp. The `run()` function accepts `node="all"` or a specific hostname, and `refresh=True` forces re-probing.

### Telemetry & Dashboard

`telemetry_payload.py` consumes the probed YAML files and produces a JSON payload for the dashboard. Each node entry includes:

- **`role_badge`** — derived from metadata or defaults to "CONTROL PLANE" / "WORKER"
- **`hardware_status`** / **`service_status`** — live health indicators
- **`headline_metric`

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:50 AM EST.*
