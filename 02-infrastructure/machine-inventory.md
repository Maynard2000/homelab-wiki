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
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose cluster worker |

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T 6C/6T @ 2.1 GHz | 16 GB DDR4 / 238 GB NVMe | Intel UHD 630 (iGPU) |
| `orin-nano` | Cortex-A78AE 8C @ 1.98 GHz | 465 GB NVMe | Orin nvgpu |
| `maynard-Z170N` | i7-6700K 4C/8T @ 4.0 GHz | 16 GB DDR4 / 3.6 TB HDD + 1.8 TB NVMe | GTX 1080 Ti 11 GB |
| `agx-orin` | Cortex-A78AE 12C @ 2.2 GHz | 59 GB eMMC + 119 GB NVMe | Orin nvgpu |
| `pihole` | Cortex-A72 4C @ 1.5 GHz | 30 GB eMMC | — |
| `appliance` | 4C @ 1.5 GHz (Pi 4B) | — | — |
| `infra-pi-01` | 4C @ 1.5 GHz (Pi 4B) | — | — |
| `sandbox` | Cortex-A72 4C @ 1.8 GHz | 7.4 GB eMMC | — |
| `worker-01` | 4C @ 1.5 GHz (Pi 4B) | — | — |

### Services & Ports (from `profile_infra.yaml`)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

Loaded models: `agx-orin` runs `Qwen4-35B-A3B-UD-IQ4_XS` (GGUF split); `maynard-Z170N` runs `qwen2.5-coder-7b`.

### Inventory Groups (`inventory.ini`)

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Isolated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/accelerated nodes; `wol=true` on `z170n` and `thinkpad-p53` |
| `[workers]` | `worker-01` | General worker |

All hosts use `ansible_user=maynard` with a shared SSH private key and `StrictHostKeyChecking` disabled for automation.

## Deployment & Wiring

### Discovery & Probing Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live node addresses, specs, and metadata.
2. **`hardware_inventory.py`** — Reads `inventory.json`, SSHes into each node, collects CPU/memory/storage/NIC/PCI data, and writes per-host YAML files (e.g., `ai-master.yaml`). Each file includes a `probed_utc` timestamp.
3. **`telemetry_payload.py`** — Aggregates per-host YAML into a dashboard payload with `updated_utc`, per-node `bars`, `specs`, `hw_specs`, `services`, and a `headline_metric` string (Online / Offline / Tap Scan Nodes).

### Drift Detection

`profile_infra.yaml` compares `roles.defined` vs. `roles.detected` and `services.defined` vs. `services.detected` for each node. The `status.drift` field reports `none` when they match. Future roles/services are excluded from drift calculations.

### Wake-on-LAN

Nodes `z170n` and `thinkpad-p53` have `wol=true` in `inventory.ini`, enabling Ansible to send magic packets to power them on before playbook execution.

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:00 PM EST.*
