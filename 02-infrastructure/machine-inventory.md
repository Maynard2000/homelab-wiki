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
| **Sandbox** | `sandbox` (`192.168.1.99`) | Experimental / testing workloads |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose worker node |

### Hardware Specs at a Glance

| Hostname | CPU | RAM | GPU / Accelerator |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T @ 2.1 GHz (6c) | 16 GB DDR4-3200 | Intel UHD 630 (iGPU) |
| `maynard-Z170N-Gaming-5` | i7-6700K @ 4.0 GHz (8t) | 16 GB DDR4-2133 | GTX 1080 Ti 11 GB |
| `orin-nano` | Cortex-A78AE (8c) | Soldered | Orin nvgpu |
| `agx-orin` | Cortex-A78AE (12c) | Soldered | Orin nvgpu |
| `pihole` | Cortex-A72 (4c) | Soldered | — |
| `infra-pi-01` | Cortex-A72 (4c) | Soldered | — |
| `appliance` | Cortex-A72 (4c) | Soldered | — |
| `sandbox` | Cortex-A72 (4c) | Soldered | — |
| `worker-01` | Cortex-A72 (4c) | Soldered | — |

### Storage Highlights

- **`maynard-Z170N-Gaming-5`**: 3× 1.8 TB HDD (Hitachi), 1× 112 GB SSD (OCZ), 1× 2 TB NVMe (Samsung 970 EVO Plus).
- **`agx-orin`**: 119 GB NVMe (Fanxiang S501) + 59 GB eMMC.
- **`orin-nano`**: 466 GB NVMe (FLEXXON PCIe M.2).
- **`ai-master`**: 239 GB NVMe (Lenovo 2280S).

### Services & Ports (Inference Nodes)

| Hostname | Service | Port | Model / Notes |
|:---|:---|:---|:---|
| `maynard-Z170N-Gaming-5` | `llama-server` | 8080 | qwen2.5-coder-7b |
| `agx-orin` | `llama-server` | 8080 | Qwen4-35B-A3B-UD-IQ4_XS |
| `agx-orin` | `qdrant` | 6333 | Vector DB |
| `agx-orin` | `raphael-rag` | 8002 | RAG service |

### Ansible Inventory Groups (`inventory.ini`)

| Group | Hosts | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | Local connection, Ansible controller |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/edge compute; WOL on `z170n` & `thinkpad-p53` |
| `[workers]` | `worker-01` | General worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN is enabled for `z170n` and `thinkpad-p53`.

## Deployment & Wiring

### Discovery & Probing Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live addresses and specs.
2. **`hardware_inventory.py`** — Reads `inventory.json`, SSHes into each node, collects CPU/memory/storage/NIC/PCI data, and writes per-host YAML files (e.g., `ai-master.yaml`).
3. **`telemetry_payload.py`** — Aggregates per-host YAML into a dashboard payload with role badges, hardware status, service status, and headline metrics.

### Drift Detection

`profile_infra.yaml` compares **defined** roles/services against **detected** roles/services. When they diverge, drift is flagged. Currently all registered nodes report `drift: none`.

### Network Topology

All nodes connect via gigabit Ethernet on the `192.168.1.0/24` subnet. MAC addresses are tracked in `inventory.ini` for WOL and DHCP reservation. The Jetson nodes (`orin-nano`, `

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:10 PM EST.*
