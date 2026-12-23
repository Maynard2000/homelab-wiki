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
| **Tier-1 Fast Tactician** | `maynard-Z170N-Gaming-5` (`192.168.1.40`) | Bare-metal GPU inference (`llama-server`) for fast code & ops tasks |
| **Tier-2 Deep Strategist** | `agx-orin` (`192.168.1.128`) | High-context deep reasoning (`llama-server`), Qdrant/RAG mirror, vision/ML offload |

### Infrastructure & Appliance Nodes

| Node / Role Slot | Hostname (`IP`) | Primary Responsibilities |
|:---|:---|:---|
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Pi-hole DNS sinkhole, network-wide ad blocking |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Supporting infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Isolated testing and experimentation |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose cluster worker |

### Hardware Specs at a Glance

| Hostname | CPU | RAM | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T @ 2.1 GHz (6c) | 32 GB DDR4 | Intel UHD 630 (iGPU) |
| `maynard-Z170N-Gaming-5` | i7-6700K @ 4.0 GHz (8t) | 16 GB DDR4 (2×8) | GTX 1080 Ti 11 GB |
| `orin-nano` | Cortex-A78AE (8c) | Soldered (Jetson) | Orin nvgpu |
| `agx-orin` | Cortex-A78AE (12c) | Soldered (Jetson) | Orin nvgpu |
| `pihole` | Cortex-A72 (4c) | Soldered (Pi 4) | — |
| `infra-pi-01` | Cortex-A72 (4c) | Soldered (Pi 4) | — |
| `appliance` | Cortex-A72 (4c) | Soldered (Pi 4) | — |
| `sandbox` | Cortex-A72 (4c) | Soldered (Pi 4) | — |
| `worker-01` | Cortex-A72 (4c) | Soldered (Pi 4) | — |

### Storage Highlights

| Hostname | Primary Drive | Secondary / Bulk |
|:---|:---|:---|
| `ai-master` | NVMe 256 GB Lenovo | — |
| `maynard-Z170N-Gaming-5` | NVMe Samsung 970 EVO 2 TB | 3× Hitachi 1.8 TB HDD + OCZ SSD |
| `orin-nano` | NVMe FLEXXON 466 GB | — |
| `agx-orin` | NVMe Fanxiang 128 GB | eMMC 59 GB |
| `pihole` | eMMC 30 GB | — |

### Services & Ports (AI Nodes)

| Hostname | Service | Port | Model / Notes |
|:---|:---|:---|:---|
| `maynard-Z170N-Gaming-5` | `llama-server` | 8080 | qwen2.5-coder-7b |
| `agx-orin` | `llama-server` | 8080 | Qwen4-35B-A3B-UD-IQ4_XS |
| `agx-orin` | `qdrant` | 6333 | Vector DB (enabled) |
| `agx-orin` | `raphael-rag` | 8002 | RAG service (enabled) |

## Deployment & Wiring

### Ansible Groups (`inventory.ini`)

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | Local connection, SSH key auth |
| `[infra]` | `pihole`, `infra-pi-01` | Raspberry Pi 4 nodes |
| `[appliances]` | `appliance`, `sandbox`, `alpine-mba` | Dedicated-purpose boxes |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/accelerated nodes |
| `[workers]` | `worker-01` | General worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN (`wol=true`) is enabled on `z170n` and `thinkpad-p53`.

### Discovery & Probing

`hardware_inventory.py` iterates over `inventory.json`, SSHes into each node, and collects:

- **CPU** — architecture, core count, model, max MHz
- **Memory** — slot count, size, type, speed
- **Block devices** — NVMe/SATA/eMMC with model and size
- **NICs** — interface state, speed, MAC, driver
- **PCI devices** — [GPU](/glossary#gpu), network, storage controllers

Output is written as per-host YAML (e.g., `maynard-z170n-gaming-5.yaml`) with a `probed_utc` timestamp. The `telemetry_payload.py` script then reads these files to populate the

---
*Curated by Raphael from Git + RAG on 2026-12-23 05:06 PM EST.*
