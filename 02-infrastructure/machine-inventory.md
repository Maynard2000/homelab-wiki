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
| **Sandbox** | `sandbox` (`192.168.1.99`) | Experimental / testing |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose worker |

### Hardware Specs (Probed)

| Hostname | CPU | RAM / GPU | Storage |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T 6C/6T @ 2.1 GHz | 16 GB DDR4-2666 / UHD 630 iGPU | 256 GB NVMe |
| `orin-nano` | Cortex-A78AE 8C @ 1.98 GHz | Orin nvgpu | 466 GB NVMe |
| `maynard-Z170N` | i7-6700K 4C/8T @ 4.0 GHz | 16 GB DDR4-2133 / GTX 1080 Ti 11 GB | 2 TB NVMe + 3×1.8 TB HDD + 112 GB SSD |
| `agx-orin` | Cortex-A78AE 12C @ 2.2 GHz | Orin nvgpu | 119 GB NVMe + 59 GB eMMC |
| `pihole` | Cortex-A72 4C @ 1.5 GHz | — | 30 GB eMMC |
| `appliance` | 4C @ 1.5 GHz (Pi 4B) | — | — |
| `infra-pi-01` | 4C @ 1.5 GHz (Pi 4B) | — | — |
| `sandbox` | Cortex-A72 4C @ 1.8 GHz | — | 7.4 GB eMMC |
| `worker-01` | 4C @ 1.5 GHz (Pi 4B) | — | — |

### Services & Ports (from `profile_infra.yaml`)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` (Qwen4-35B-A3B) | 8080 | `llama-server.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `maynard-Z170N` | `llama-server` (qwen2.5-coder-7b) | 8080 | `llama-server.service` |

### Drift Status

All registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`) report **drift: none** — defined and detected states are in sync. Future roles (e.g., `vision-inference`, `ml-offload` on `agx-orin`; `code-scout` on `maynard-Z170N`) are excluded from drift calculations.

## Deployment & Wiring

### Ansible Groups (`inventory.ini`)

| Group | Hosts | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/AI nodes; WOL on `z170n`, `thinkpad-p53` |
| `[workers]` | `worker-01` | General worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. `ansible_python_interpreter` is set to `auto_silent` and `StrictHostKeyChecking` is relaxed globally.

### Hardware Discovery Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live host data.
2. **`hardware_inventory.py`** — Reads `inventory.json`, SSHes into each node, probes CPU/memory/storage/NIC/PCI, and writes per-host YAML (e.g., `agx-orin.yaml`).
3. **`telemetry_payload.py`** — Consumes the YAML files and `inventory.json` to produce the dashboard JSON payload with role badges, hardware status, service status, and headline metrics.

### IP Addressing Note

IPs in `inventory.ini` (e.g., `192.168.1.40` for `z170n`) may differ from probed IPs in the YAML files (e.g., `192.168.1

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:49 PM EST.*
