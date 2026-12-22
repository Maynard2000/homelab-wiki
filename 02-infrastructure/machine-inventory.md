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
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance role |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Isolated testing and experimentation |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose cluster worker |

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T 6C @ 2.1 GHz | 16 GB DDR4 / 256 GB NVMe | UHD 630 (iGPU) |
| `maynard-Z170N-Gaming-5` | i7-6700K 8T @ 4.0 GHz | 16 GB DDR4 / 2 TB NVMe + 3×1.8 TB HDD | GTX 1080 Ti 11 GB |
| `orin-nano` | Cortex-A78AE 8C @ 1.98 GHz | 465 GB NVMe | Orin nvgpu |
| `agx-orin` | Cortex-A78AE 12C @ 2.2 GHz | 119 GB NVMe + 59 GB eMMC | Orin nvgpu |
| `pihole` | Cortex-A72 4C @ 1.5 GHz | 30 GB eMMC | — |
| `infra-pi-01` | 4C @ 1.5 GHz (Pi 4B) | — | — |
| `appliance` | 4C @ 1.5 GHz (Pi 4B) | — | — |
| `sandbox` | Cortex-A72 4C @ 1.8 GHz | 7.4 GB eMMC | — |
| `worker-01` | 4C @ 1.5 GHz (Pi 4B) | — | — |

### Services & Ports

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `maynard-Z170N-Gaming-5` | `llama-server` | 8080 | `llama-server.service` |

### Loaded Models (Detected)

- **`agx-orin`** → `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on `:8080`
- **`maynard-Z170N-Gaming-5`** → `qwen2.5-coder-7b` on `:8080`

### Drift Status

All registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`) report **drift: none** — defined roles and detected roles are in sync. Future roles (e.g., `vision-inference`, `ml-offload` on `agx-orin`; `code-scout` on `maynard-Z170N-Gaming-5`) are excluded from drift calculations.

## Deployment & Wiring

### Ansible Groups (`inventory.ini`)

| Group | Hosts | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated-purpose Pi nodes |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/edge compute; `wol=true` on `z170n` & `thinkpad-p53` |
| `[workers]` | `worker-01` | General worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN is enabled for `z170n` and `thinkpad-p53`.

### Hardware Inventory Probing

`hardware_inventory.py` reads `inventory.json`, SSHes into each node, and collects:

- **CPU** — architecture, core count, model, max MHz
- **Memory** — slot count, per-slot size/type/speed
- **Block devices** — NVMe, SATA, eMMC with model and capacity
- **NICs** — interface state, speed, [MAC](/glossary#mac), driver
- **PCI devices** — [GPU](/glossary#gpu), network controllers, NVMe controllers

Output is written as per-host [YAML](/glossary#yaml)

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:05 PM EST.*
