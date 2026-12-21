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
| **Tier-2 Deep Strategist** | `agx-orin` (`192.168.1.128`) | High-context deep reasoning (`llama-server`), Qdrant/RAG mirror |
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Pi-hole DNS sinkhole |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Experimentation & testing |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose worker node |

### Hardware Specs at a Glance

| Hostname | CPU | RAM | GPU; Storage |
| :--- | :--- | :--- | :--- |
| `ai-master` | i5-8500T 6C/6T | 16 GB DDR4 | UHD 630 (iGPU); 238 GB NVMe |
| `orin-nano` | Cortex-A78AE 8C | — | Orin nvgpu; 466 GB NVMe |
| `maynard-Z170N` | i7-6700K 4C/8T | 16 GB DDR4 | GTX 1080 Ti 11 GB; 2 TB NVMe + 3×1.8 TB HDD |
| `agx-orin` | Cortex-A78AE 12C | — | Orin nvgpu; 119 GB NVMe + 59 GB eMMC |
| `pihole` | Cortex-A72 4C | — | —; 30 GB eMMC |
| `appliance` | 4C @ 1.5 GHz | — | —; — |
| `infra-pi-01` | 4C @ 1.5 GHz | — | —; — |
| `sandbox` | Cortex-A72 4C | — | —; 7.4 GB eMMC |
| `worker-01` | 4C @ 1.5 GHz | — | —; — |

### Services & Ports (AI Nodes)

| Hostname | Service | Port | Model / Notes |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | Qwen4-35B-A3B-UD-IQ4_XS |
| `agx-orin` | `raphael-rag` | 8002 | RAG pipeline |
| `agx-orin` | `qdrant` | 6333 | Vector DB |
| `maynard-Z170N` | `llama-server` | 8080 | qwen2.5-coder-7b |

### Ansible Groups (`inventory.ini`)

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS & infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/AI nodes; `wol=true` on z170n & thinkpad |
| `[workers]` | `worker-01` | General-purpose |

## Deployment & Wiring

### Discovery & Probing

`hardware_inventory.py` iterates all nodes listed in `inventory.json`, SSHes into each host, and collects:

- **CPU** — architecture, core count, model name, max MHz
- **Memory** — slot count, per-slot size/type/speed
- **Block devices** — NVMe, SATA, eMMC with model and capacity
- **NICs** — interface state, link speed, MAC address, driver
- **PCI devices** — [GPU](/glossary#gpu), network controllers, NVMe controllers

Output is written as per-host YAML files (e.g., `agx-orin.yaml`, `ai-master.yaml`) with a `probed_utc` timestamp. The script requires `inventory.json` to exist; run `discover_nodes` first if it's missing.

### Telemetry & Dashboard

`telemetry_payload.py` reads the per-host YAML files and produces a JSON payload for the dashboard. Each node entry includes:

- **`role_badge`** — e.g., "CONTROL PLANE" or "WORKER"
- **`hardware_status`** / **`service_status`** — live health indicators
- **`headline_metric`** — "Online", "Offline", or "Tap Scan Nodes" depending on reachability
- **`bars`**, **`specs`**, **`hw_specs`**, **`services`** — detailed breakdowns

### Drift Detection

`profile_infra.yaml` compares `defined` roles/services against `detected` roles/services. When they diverge, drift is flagged. Currently all registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`) report `drift: none`.

### IP Address Reconciliation

IPs in `inventory.ini` (static Ansible targets) may differ from live-probed IPs in the YAML files. The canonical live addresses come from `inventory.json` and the per-host YAML probes. For example, `inventory.ini

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:31 PM EST.*
