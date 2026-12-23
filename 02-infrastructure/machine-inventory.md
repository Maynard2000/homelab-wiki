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

### Hardware Specs (Probed)

| Hostname | CPU | RAM | GPU; Storage |
| :--- | :--- | :--- | :--- |
| `ai-master` | i5-8500T 6C/6T | 16 GB DDR4 | UHD 630 (iGPU); 256 GB NVMe |
| `orin-nano` | Cortex-A78AE 8C | — | Orin nvgpu; 466 GB NVMe |
| `maynard-Z170N` | i7-6700K 4C/8T | 16 GB DDR4 | GTX 1080 Ti 11 GB; 2 TB NVMe + 3×1.8 TB HDD |
| `agx-orin` | Cortex-A78AE 12C | — | Orin nvgpu; 119 GB NVMe + 59 GB eMMC |
| `pihole` | Cortex-A72 4C | — | —; 30 GB eMMC |
| `infra-pi-01` | Cortex-A72 4C | — | —; — |
| `appliance` | Cortex-A72 4C | — | —; — |
| `sandbox` | Cortex-A72 4C | — | —; 7.4 GB eMMC |
| `worker-01` | Cortex-A72 4C | — | —; — |

### Services & Ports

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

### Drift Status

All registered nodes currently report **drift: none** — defined roles and detected roles are in alignment. `agx-orin` has future roles (`vision-inference`, `ml-offload`) excluded from drift calculations. `maynard-Z170N` has a future role (`code-scout`) also excluded.

## Deployment & Wiring

### Ansible Inventory Groups

`inventory.ini` organizes hosts into five groups:

- **[control]** — `ai-master` (local connection, Ansible controller)
- **[infra]** — `pihole`, `infra-pi-01`
- **[appliances]** — `appliance`, `sandbox`
- **[compute]** — `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` (WoL-enabled)
- **[workers]** — `worker-01`

All hosts use `ansible_user=maynard` with a shared SSH private key. `z170n` and `thinkpad-p53` have `wol=true` for Wake-on-LAN power management.

### Hardware Discovery Pipeline

1. `hardware_inventory.py` reads `inventory.json` for the node list.
2. It SSHes into each node and probes CPU (`lscpu`), memory (`dmidecode`), block devices (`lsblk`), NICs (`ip`), and PCI devices (`lspci`).
3. Results are written as per-host YAML files (e.g., `agx-orin.yaml`, `orin-nano.yaml`) with a `probed_utc` timestamp.
4. `telemetry_payload.py` loads these YAML files alongside `inventory.json` metadata to produce the dashboard payload with `hw_specs`, `services`, `bars`, and `headline_metric` fields.

### IP Address Reconciliation

`inventory.ini` and probed YAML files may show different IPs due to DHCP changes. The authoritative runtime addresses come from `inventory.json` (referenced via `${INVENTORY.*.ip}` variables in `profile_infra.yaml`). The `inventory.ini` static IPs should be updated to match after any DHCP lease change.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | Automation tool that SSHes into machines to configure and manage them using declarative playbooks. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **Drift** | The difference between what you *defined* (intent) and what's *detected* (reality) on a node. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:47 PM EST.*
