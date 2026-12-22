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
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance role |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Testing and experimentation |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose worker node |

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T 6c/6t @ 2.1 GHz | 16 GB DDR4 / 238 GB NVMe | Intel UHD 630 (iGPU) |
| `orin-nano` | Cortex-A78AE 8c @ 1.98 GHz | 465 GB NVMe | Orin nvgpu |
| `maynard-Z170N` | i7-6700K 8c/8t @ 4.0 GHz | 16 GB DDR4 / 3.6 TB HDD + 1.8 TB NVMe | GTX 1080 Ti 11 GB |
| `agx-orin` | Cortex-A78AE 12c @ 2.2 GHz | 59 GB eMMC + 119 GB NVMe | Orin nvgpu |
| `pihole` | Cortex-A72 4c @ 1.5 GHz | 30 GB eMMC | — |
| `appliance` | 4c @ 1.5 GHz (Pi 4B) | — | — |
| `infra-pi-01` | 4c @ 1.5 GHz (Pi 4B) | — | — |
| `sandbox` | Cortex-A72 4c @ 1.8 GHz | 7.4 GB eMMC | — |
| `worker-01` | 4c @ 1.5 GHz (Pi 4B) | — | — |

### Services & Ports (Defined in `profile_infra.yaml`)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

### Drift Status

All registered nodes currently report `drift: none` — defined roles match detected roles. Loaded models:

- **`agx-orin`** `:8080` → `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **`maynard-Z170N`** `:8080` → `qwen2.5-coder-7b`

## Deployment & Wiring

### Ansible Inventory Groups (`inventory.ini`)

| Group | Hosts | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated-purpose Pi nodes |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/edge compute; `wol=true` on `z170n` and `thinkpad-p53` |
| `[workers]` | `worker-01` | General worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN is enabled for `z170n` and `thinkpad-p53`.

### Discovery & Probing Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live addresses and specs.
2. **`hardware_inventory.py`** — Reads `inventory.json`, SSHes to each node, collects `lscpu`, `lsblk`, `ip addr`, `lspci`, and `dmidecode` data, writes per-host YAML (e.g., `ai-master.yaml`).
3. **`telemetry_payload.py`** — Aggregates per-host YAML into a dashboard-ready JSON payload with `updated_utc`, per-node `specs`, `hw_specs`, `services`, `bars`, and headline metrics.

### IP Reconciliation Note

IPs in `inventory.ini` (static Ansible targets) may differ from IPs in probed YAML files (live DHCP addresses). The canonical live IP is whatever `inventory.json` resolves at runtime. For example, `agx-orin

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:25 AM EST.*
