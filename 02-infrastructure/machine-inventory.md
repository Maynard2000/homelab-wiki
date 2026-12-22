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
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Network-wide DNS sinkhole and ad-blocking |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Supporting infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Isolated testing and experimentation |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose cluster worker |

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T, 6c, x86_64 | 16 GB DDR4 / 256 GB NVMe | Intel UHD 630 (iGPU) |
| `orin-nano` | Cortex-A78AE, 8c, aarch64 | 466 GB NVMe | Orin (nvgpu) |
| `maynard-Z170N` | i7-6700K, 8c, x86_64 | 16 GB DDR4 / 3.8 TB | GTX 1080 Ti 11 GB |
| `agx-orin` | Cortex-A78AE, 12c, aarch64 | 59 GB eMMC + 119 GB NVMe | Orin (nvgpu) |
| `pihole` | Cortex-A72, 4c, aarch64 | 30 GB eMMC | — |
| `appliance` | 4c, aarch64 (Pi 4B) | — | — |
| `infra-pi-01` | 4c, aarch64 (Pi 4B) | — | — |
| `sandbox` | Cortex-A72, 4c, aarch64 | 7.4 GB eMMC | — |
| `worker-01` | 4c, aarch64 (Pi 4B) | — | — |

### Services & Ports

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

### Inventory Groups (`inventory.ini`)

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | Local connection, Ansible controller |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Isolated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/accelerated nodes; WOL on `z170n` & `thinkpad-p53` |
| `[workers]` | `worker-01` | General-purpose worker |

## Deployment & Wiring

### Discovery & Probing

`hardware_inventory.py` reads `inventory.json` and SSHes into each node to collect CPU topology, memory slots, block devices, NIC state, and PCI devices. Output is written as per-host YAML files (e.g., `agx-orin.yaml`, `orin-nano.yaml`) with a `probed_utc` timestamp. Run with `node=all` to refresh every machine, or target a single host.

### Telemetry Pipeline

`telemetry_payload.py` consumes the probed YAML files and `inventory.json` to produce a dashboard-ready JSON payload. Each node entry includes:

- **`role_badge`** — derived from metadata or defaults to "CONTROL PLANE" / "WORKER"
- **`hardware_status`** and **`service_status`** — live indicators
- **`headline_metric`** — shows "Online", "Offline", or "Tap Scan Nodes" depending on reachability
- **`bars`**, **`specs`**, **`hw_specs`**, **`services`** — detailed breakdowns

### Drift Detection

`profile_infra.yaml` compares `defined` roles/services against `detected` ones. When they diverge, drift is flagged (e.g., `drift: none` means aligned). The `future` state is excluded from drift calculations, allowing planned work without false positives.

### Ansible Connectivity

All hosts use `ansible_user=maynard` with a shared SSH private key. `ai-master` uses `ansible_connection=local` since it is the controller. Wake-on-LAN (`wol=true`) is configured for `z170n` and `thinkpad-p53` to power them on demand.

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:13 AM EST.*
