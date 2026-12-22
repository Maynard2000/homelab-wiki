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
| **Tier-2 Deep Strategist** | `agx-orin` (`192.168.1.128`) | High-context deep reasoning (`llama-server`), Qdrant/RAG mirror, vision/ML offload |
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Network-wide DNS sinkhole |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Infrastructure utilities |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Experimental / disposable testing |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose cluster worker |

### Hardware Specs at a Glance

| Hostname | CPU | RAM | GPU / Accelerator |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T 6C @ 2.1 GHz | 16 GB DDR4 | Intel UHD 630 (iGPU) |
| `maynard-Z170N-Gaming-5` | i7-6700K 8T @ 4.0 GHz | 16 GB DDR4 | GTX 1080 Ti 11 GB |
| `orin-nano` | Cortex-A78AE 8C @ 1.98 GHz | (onboard) | Orin nvgpu |
| `agx-orin` | Cortex-A78AE 12C @ 2.2 GHz | (onboard) | Orin nvgpu |
| `pihole` | Cortex-A72 4C @ 1.5 GHz | (onboard) | — |
| `appliance` | 4C @ 1.5 GHz (Pi 4B) | (onboard) | — |
| `infra-pi-01` | 4C @ 1.5 GHz (Pi 4B) | (onboard) | — |
| `sandbox` | Cortex-A72 4C @ 1.8 GHz | (onboard) | — |
| `worker-01` | 4C @ 1.5 GHz (Pi 4B) | (onboard) | — |

### Storage Highlights

| Hostname | Primary Drive | Secondary / Bulk |
|:---|:---|:---|
| `ai-master` | NVMe Lenovo 256 GB | — |
| `maynard-Z170N-Gaming-5` | NVMe Samsung 970 EVO 2 TB | 3× 1.8 TB HDD + 112 GB SSD |
| `orin-nano` | NVMe FLEXXON 466 GB | — |
| `agx-orin` | NVMe Fanxiang 128 GB | eMMC 59 GB |
| `pihole` | eMMC 30 GB | — |
| `sandbox` | eMMC 7.4 GB | — |

### Services & Ports (Active Nodes)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `maynard-Z170N-Gaming-5` | `llama-server` | 8080 | `llama-server.service` |

Loaded models: `agx-orin` runs **Qwen4-35B-A3B-UD-IQ4_XS** (GGUF, 2-shard); `maynard-Z170N-Gaming-5` runs **qwen2.5-coder-7b**.

### Ansible Groups (`inventory.ini`)

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra utilities |
| `[appliances]` | `appliance`, `sandbox` | Dedicated / experimental |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU & AI workloads |
| `[workers]` | `worker-01` | General-purpose |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN (`wol=true`) is enabled on `z170n` and `thinkpad-p53`.

## Deployment & Wiring

### Discovery & Probing Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live addresses, SSH ports, FQDNs, and basic specs.
2. **`hardware_inventory.py`** — Reads `inventory.json`, SSHes into each node, collects `lscpu`, `lsblk`, `ip addr`, `lspci`, `dmidecode` data, and writes per-host YAML (e.g., `agx-orin.yaml`). Each file includes a `probed_utc` timestamp.
3. **`telemetry_payload.py`** — Aggregates per-host YAML into a dashboard payload with `updated_utc`, per-node `

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:07 AM EST.*
