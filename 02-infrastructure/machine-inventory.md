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

| Hostname | CPU | RAM | GPU / Accelerator |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T @ 2.1 GHz (6c) | 16 GB DDR4-2666 | Intel UHD 630 (iGPU) |
| `maynard-Z170N-Gaming-5` | i7-6700K @ 4.0 GHz (8t) | 16 GB DDR4-2133 | GTX 1080 Ti 11 GB |
| `orin-nano` | Cortex-A78AE (8c) | Soldered | Orin nvgpu |
| `agx-orin` | Cortex-A78AE (12c) | Soldered | Orin nvgpu |
| `pihole` | Cortex-A72 (4c) | — | None |
| `appliance` | Cortex-A72 (4c) | — | None |
| `infra-pi-01` | Cortex-A72 (4c) | — | None |
| `sandbox` | Cortex-A72 (4c) | — | None |
| `worker-01` | Cortex-A72 (4c) | — | None |

### Storage Highlights

| Hostname | Primary Drive | Secondary / Bulk |
|:---|:---|:---|
| `ai-master` | NVMe 256 GB Lenovo | — |
| `maynard-Z170N-Gaming-5` | NVMe 2 TB Samsung 970 EVO+ | 3× 1.8 TB SATA HDD + 120 GB SSD |
| `orin-nano` | NVMe 466 GB FLEXXON | — |
| `agx-orin` | NVMe 128 GB Fanxiang S501 | eMMC 59 GB |

### Services & Ports (Defined)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N-Gaming-5` | `llama-server` | 8080 | `llama-server.service` |

### Drift Status

All registered nodes in `profile_infra.yaml` currently report **drift: none** — defined roles and detected roles are in alignment. The `agx-orin` has future roles (`vision-inference`, `ml-offload`) excluded from drift calculations. Loaded models are tracked: `agx-orin` runs `Qwen4-35B-A3B-UD-IQ4_XS` and `maynard-Z170N-Gaming-5` runs `qwen2.5-coder-7b`.

## Deployment & Wiring

### Ansible Inventory Groups

`inventory.ini` organizes hosts into five groups:

| Group | Hosts | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | Local connection (`ansible_connection=local`) |
| `[infra]` | `pihole`, `infra-pi-01` | DNS & infra services |
| `[appliances]` | `appliance`, `sandbox` | Isolated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/accelerated nodes; `z170n` and `thinkpad-p53` have WOL enabled |
| `[workers]` | `worker-01` | General worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN (`wol=true`) is configured for `z170n` and `thinkpad-p53` to allow power management.

### Discovery & Probing Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live addresses and specs.
2. **`hardware_inventory.py`** — Reads `inventory.json`, SSHes into each node, collects CPU/memory/storage/NIC/PCI data, and writes per-host YAML files (e.g., `ai-master.yaml`).
3. **`telemetry_payload.py`** — Aggregates per-host YAML into a dashboard payload with role badges, hardware status

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:04 PM EST.*
