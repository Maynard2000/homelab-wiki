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
| **DNS / Ad-Block** | `pihole` (`192.168.1.2`) | Network-wide DNS filtering and ad-blocking |
| **Infra Pi** | `infra-pi-01` (`192.168.1.110`) | Supporting infrastructure services |
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Isolated testing and experimentation |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose cluster worker |

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T 6C x86_64 | 16 GB DDR4 / 238 GB NVMe | Intel UHD 630 (iGPU) |
| `orin-nano` | Cortex-A78AE 8C aarch64 | 465 GB NVMe | Orin nvgpu |
| `maynard-Z170N-Gaming-5` | i7-6700K 8C x86_64 | 16 GB DDR4 / 3.6 TB HDD + 1.8 TB NVMe | GTX 1080 Ti 11 GB |
| `agx-orin` | Cortex-A78AE 12C aarch64 | 59 GB eMMC + 119 GB NVMe | Orin nvgpu |
| `pihole` | Cortex-A72 4C aarch64 | 30 GB eMMC | — |
| `infra-pi-01` | 4C aarch64 | — | — |
| `appliance` | 4C aarch64 | — | — |
| `sandbox` | Cortex-A72 4C aarch64 | 7.4 GB eMMC | — |
| `worker-01` | 4C aarch64 | — | — |

### Services & Ports

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N-Gaming-5` | `llama-server` | 8080 | `llama-server.service` |

### Drift Status

All registered nodes in `profile_infra.yaml` currently report **drift: none** — defined roles and detected roles are in alignment. The `agx-orin` has **future** roles planned (`vision-inference`, `ml-offload`) and a future `vision-model` service, excluded from drift calculations.

## Deployment & Wiring

### Ansible Groups (`inventory.ini`)

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | `ansible_connection=local` |
| `[infra]` | `pihole`, `infra-pi-01` | Standard SSH |
| `[appliances]` | `appliance`, `sandbox` | Standard SSH |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | `wol=true` on z170n, p53 |
| `[workers]` | `worker-01` | Standard SSH |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN is enabled for `z170n` and `thinkpad-p53`.

### Discovery & Probing Pipeline

1. **`discover_nodes`** — Populates `inventory.json` with live addresses and specs.
2. **`hardware_inventory.py`** — Reads `inventory.json`, SSHes into each node, collects CPU/memory/storage/NIC/PCI data, and writes per-host YAML (e.g., `agx-orin.yaml`).
3. **`telemetry_payload.py`** — Aggregates per-host YAML into a dashboard payload with role badges, hardware status, service status, and headline metrics.

### IP Address Reconciliation

IPs in `inventory.ini` (static Ansible targets) may differ from probed IPs in per-host YAML files. The authoritative runtime address is resolved via `${INVENTORY.<host>.ip}` from `inventory.json`. For example, `agx-orin` is listed at `192.168.1.42` in `inventory.ini` but probed at `192.168.1.128` — the variable reference in `profile_infra.yaml` resolves to the live address automatically.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **NIC** | Network Interface Card — the hardware port that connects a machine to the network. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:32 PM EST.*
