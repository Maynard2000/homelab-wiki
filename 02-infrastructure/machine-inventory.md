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
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Pi-hole DNS sinkhole and ad-blocking |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Infrastructure support services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Isolated testing and experimentation |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose cluster worker |

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T @ 2.1 GHz, 6c | 16 GB DDR4 / 256 GB NVMe | Intel UHD 630 (iGPU) |
| `orin-nano` | Cortex-A78AE, 8c @ 1.98 GHz | 465 GB NVMe | Orin nvgpu |
| `maynard-Z170N` | i7-6700K @ 4.0 GHz, 8c | 16 GB DDR4 / 2 TB NVMe + 3×1.8 TB HDD | GTX 1080 Ti 11 GB |
| `agx-orin` | Cortex-A78AE, 12c @ 2.2 GHz | 119 GB NVMe + 59 GB eMMC | Orin nvgpu |
| `pihole` | Cortex-A72, 4c @ 1.5 GHz | 30 GB eMMC | — |
| `infra-pi-01` | 4c @ 1.5 GHz | — | — |
| `appliance` | 4c @ 1.5 GHz | — | — |
| `sandbox` | Cortex-A72, 4c @ 1.8 GHz | 7.4 GB eMMC | — |
| `worker-01` | 4c @ 1.5 GHz | — | — |

### Services & Ports (Defined)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

### Drift Status

All registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`) report **drift: none** — defined roles and detected services are in alignment. Loaded models are tracked: `agx-orin` runs `Qwen4-35B-A3B-UD-IQ4_XS`, `maynard-Z170N` runs `qwen2.5-coder-7b`.

## Deployment & Wiring

### Ansible Groups (`inventory.ini`)

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS & infra support |
| `[appliances]` | `appliance`, `sandbox` | Isolated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/AI nodes; `z170n` has WOL |
| `[workers]` | `worker-01` | General worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. `ansible_python_interpreter=auto_silent` is set globally.

### Discovery & Probing

`hardware_inventory.py` reads `inventory.json`, SSHes into each node, and collects:

- **CPU** — architecture, core count, model, max MHz
- **Memory** — slot population, type, speed
- **Block devices** — NVMe/eMMC/SATA with size and rotation status
- **NICs** — link state, speed, [MAC](/glossary#mac), driver
- **PCI devices** — [GPU](/glossary#gpu), network, storage controllers

Output is written as per-host YAML (e.g., `agx-orin.yaml`, `ai-master.yaml`) with a `probed_utc` timestamp. The `telemetry_payload.py` script then reads these files to populate the dashboard with live bars, specs, and service status.

### Wake-on-LAN

Nodes `z170n` and `thinkpad-p53` have `wol=true` in `inventory.ini`, enabling Ansible to power them on via magic packet before running playbooks.

### Playbook Flow

1. **Discover** — `discover_nodes` populates `inventory.json` from live network scans.
2. **Probe** — `

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:55 PM EST.*
