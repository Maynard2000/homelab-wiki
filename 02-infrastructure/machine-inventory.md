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
| **Appliance** | `appliance` (`192.168.1.167`) | Dedicated appliance workload |
| **Sandbox** | `sandbox` (`192.168.1.99`) | Isolated testing and experimentation |
| **Worker** | `worker-01` (`192.168.1.196`) | General-purpose cluster worker |

### Hardware Specs (Probed)

| Hostname | CPU | RAM / Storage | GPU |
|:---|:---|:---|:---|
| `ai-master` | i5-8500T 6C x86_64 | 16 GB DDR4 / 256 GB NVMe | Intel UHD 630 (iGPU) |
| `orin-nano` | Cortex-A78AE 8C aarch64 | 465 GB NVMe | Orin (nvgpu) |
| `maynard-Z170N` | i7-6700K 8C x86_64 | 16 GB DDR4 / 2 TB NVMe + 3×1.8 TB HDD | GTX 1080 Ti 11 GB |
| `agx-orin` | Cortex-A78AE 12C aarch64 | 119 GB NVMe + 59 GB eMMC | Orin (nvgpu) |
| `pihole` | Cortex-A72 4C aarch64 | 30 GB eMMC | — |
| `infra-pi-01` | 4C aarch64 | — | — |
| `appliance` | 4C aarch64 | — | — |
| `sandbox` | Cortex-A72 4C aarch64 | 7.4 GB eMMC | — |
| `worker-01` | 4C aarch64 | — | — |

### Services & Ports (from `profile_infra.yaml`)

| Hostname | Service | Port | Unit |
|:---|:---|:---|:---|
| `agx-orin` | `llama-server` | 8080 | `llama-server.service` |
| `agx-orin` | `qdrant` | 6333 | `qdrant.service` |
| `agx-orin` | `raphael-rag` | 8002 | `raphael-rag.service` |
| `maynard-Z170N` | `llama-server` | 8080 | `llama-server.service` |

### Drift Status

All registered nodes currently report **drift: none** — defined roles match detected roles. Loaded models:

- `agx-orin` → `Qwen4-35B-A3B-UD-IQ4_XS` on `:8080`
- `maynard-Z170N` → `qwen2.5-coder-7b` on `:8080`

## Deployment & Wiring

### Ansible Groups (`inventory.ini`)

| Group | Members | Notes |
|:---|:---|:---|
| `[control]` | `ai-master` | Local connection, Ansible controller |
| `[infra]` | `pihole`, `infra-pi-01` | DNS + infra services |
| `[appliances]` | `appliance`, `sandbox` | Dedicated workloads |
| `[compute]` | `z170n`, `orin-nano`, `agx-orin`, `thinkpad-p53` | GPU/edge AI; WOL on `z170n` & `thinkpad-p53` |
| `[workers]` | `worker-01` | General worker |

All hosts use `ansible_user=maynard` with a shared SSH private key. Wake-on-LAN is enabled on `z170n` and `thinkpad-p53`.

### Hardware Inventory Probing

`hardware_inventory.py` reads `inventory.json`, SSHes into each node, and writes per-host YAML files. The `run()` function accepts `node="all"` or a specific hostname, with a `refresh` flag to force re-probe. Output includes CPU lines, GPU lines, block devices, NIC lines, and PCI devices — all captured with a `probed_utc` timestamp.

### Telemetry & Dashboard

`telemetry_payload.py` assembles the dashboard payload. For each node it resolves:

- **Role badge** — defaults to "CONTROL PLANE" for `ai-master`, "WORKER" otherwise.
- **Hardware status** and **service status** — derived from probed YAML and [systemd](/glossary#systemd) state.
- **Headline metric** — shows "Online", "Offline", or "Tap Scan Nodes" depending on live reachability.
- **Bars, specs, and services** — rendered from `load_hw_specs()` and service definitions.

The final payload includes `updated_utc` and a `nodes` array consumed by the Raphael web UI.

### Playbook & IaC Layout

The `~/homelab-iac`

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:18 PM EST.*
