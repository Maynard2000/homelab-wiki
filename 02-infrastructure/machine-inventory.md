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

| Hostname | CPU | RAM | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T @ 2.1 GHz (6c) | 16 GB DDR4-2666 | UHD 630 (iGPU) |
| `maynard-Z170N-Gaming-5` | i7-6700K @ 4.0 GHz (8t) | 16 GB DDR4-2133 | GTX 1080 Ti 11 GB |
| `orin-nano` | Cortex-A78AE ×8 @ 1.98 GHz | (onboard) | Orin nvgpu |
| `agx-orin` | Cortex-A78AE ×12 @ 2.2 GHz | (onboard) | Orin nvgpu |
| `pihole` | Cortex-A72 ×4 @ 1.5 GHz | (onboard) | — |
| `appliance` | Cortex-A72 ×4 @ 1.5 GHz | (onboard) | — |
| `infra-pi-01` | Cortex-A72 ×4 @ 1.5 GHz | (onboard) | — |
| `sandbox` | Cortex-A72 ×4 @ 1.8 GHz | (onboard) | — |
| `worker-01` | Cortex-A72 ×4 @ 1.5 GHz | (onboard) | — |

### Storage Highlights

| Hostname | Primary Storage | Secondary |
|:---|:---|:---|
| `ai-master` | NVMe 256 GB (Lenovo) | — |
| `maynard-Z170N-Gaming-5` | NVMe 2 TB (Samsung 970 EVO+) | 3× 1.8 TB SATA HDD + 120 GB SSD |
| `orin-nano` | NVMe 466 GB (Flexxon) | — |
| `agx-orin` | NVMe 119 GB (Fanxiang S501) | eMMC 59 GB |

### Inference Services & Models

| Hostname | Service | Port | Loaded Model |
|:---|:---|:---|:---|
| `maynard-Z170N-Gaming-5` | `llama-server` | 8080 | qwen2.5-coder-7b |
| `agx-orin` | `llama-server` | 8080 | Qwen4-35B-A3B-UD-IQ4_XS |
| `agx-orin` | `qdrant` | 6333 | — |
| `agx-orin` | `raphael-rag` | 8002 | — |

### Drift Status

All registered nodes in `profile_infra.yaml` report **drift: none** — defined roles match detected roles. Future roles (e.g., `vision-inference`, `ml-offload` on `agx-orin`; `code-scout` on `maynard-Z170N-Gaming-5`) are excluded from drift calculations.

## Deployment & Wiring

### Ansible Groups (`inventory.ini`)

| Group | Hosts | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Isolated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/edge compute; `wol=true` on z170n & p53 |
| `[workers]` | `worker-01` | General worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN is enabled on `z170n` and `thinkpad-p53`.

### Discovery & Probing Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live addresses, MACs, and basic specs.
2. **`hardware_inventory.py`** — SSHes into each node, runs `lscpu`, `lsblk`, `ip link`, `lspci`, and writes per-host YAML (e.g., `ai-master.yaml`).
3. **`telemetry_payload.py`** — Aggregates per-host YAML + `profile_infra.yaml` into a JSON payload for the dashboard. Each node gets

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:41 PM EST.*
