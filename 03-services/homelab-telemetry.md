# homelab-telemetry

## Purpose & Architecture

The `homelab-telemetry` project is a lightweight, zero-dependency telemetry pipeline built for workload correlation and AI right-sizing across a mixed fleet of x86 Ubuntu nodes, NVIDIA Jetson boards, and diskless Alpine Raspberry Pis. It collects hardware metrics, stores them in a SQLite WAL-mode database, and surfaces them through Grafana dashboards accessible at `https://maynard-homelab.dev`.

### Architecture Overview

The system follows a three-tier hub-and-spoke model:

1. **Telemetry Agents** run on every cluster node as a Python stdlib-only service. They sample system metrics at 2-second intervals and emit 30-second rolling averages via HTTP POST to the central collector.
2. **Telemetry Server** on `infra-pi-01` (`192.168.1.110`) receives ingested data and persists it to a SQLite database at `/mnt/telemetry-data/telemetry.db` using WAL mode for concurrent read/write performance.
3. **Grafana** (`:3000`) reads directly from the SQLite database via the `frser-sqlite-datasource` plugin, fronted by a Caddy reverse proxy at `192.168.1.2` serving `https://maynard-homelab.dev`.

```text
Cluster Nodes ──HTTP POST (30s)──▶ infra-pi-01 :8091 ──▶ telemetry.db
                                                        │
                                              Grafana :3000 (read-only)
                                                        │
                                              Caddy ──▶ maynard-homelab.dev
```

## Configuration & Components

### Telemetry Agent

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second rolling windows before being POSTed to the collector at `/api/ingest`.

### Telemetry Server & Collector API

The server on `infra-pi-01` listens on port `8091` and exposes a REST-style API:

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/series?mins=60` | Recent time-series across nodes |
| `POST` | `/api/inventory` | Upsert static hardware specs |
| `POST` | `/api/ingest` | Insert 30s averaged metric |
| `POST` | `/api/events` | Record activity annotations |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` contains three core tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Lightweight activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Payload Assembly (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` orchestrates topology-aware payload construction. It merges:

- **`INV_JSON`** — Node inventory from the topology module.
- **`thresholds.json`** (`telemetry_cfg/`) — Per-metric scoring thresholds.
- **`node_metadata.json`** (`telemetry_cfg/`) — Role badges, purpose strings, expected services.
- **`profile_infra.yaml`** (`~/homelab-iac/`) — Infrastructure profile defining node services; merged into metadata to auto-populate `expected_services`.

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto `node_metadata.json`, ensuring Grafana dashboards and health scoring reflect the actual declared service topology.

## Deployment & Wiring

### Ports & Network

| Host | Port | Role |
|------|------|------|
| `infra-pi-01` (`192.168.1.110`) | `8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `3000` | Grafana (read-only) |
| Caddy (`192.168.1.2`) | `443` | TLS termination → `maynard-homelab.dev` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot artifact, ensuring telemetry survives diskless reboots.

### Ansible & Automation Integration

The `homelab-iac` Ansible callback plugin emits events to `/api/events`, allowing deployment actions to appear as annotations in Grafana. Raphael workflows also POST events for AI time-window labeling, enabling correlation between infrastructure changes and metric anomalies.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **WAL** | Write-Ahead Logging — a SQLite journaling mode that allows concurrent reads during writes by appending changes to a separate log file before committing to the main database. |
| **DMI** | Desktop Management Interface — a standard for exposing hardware information (manufacturer, serial, BIOS) readable via `dmidecode`. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here via quirk to avoid instability with the ASMedia bridge. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3.x host controller standard; VL805 is a common Raspberry Pi variant. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless Alpine Pis to load their OS image. |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless/alpine systems. |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication; terminated by Caddy at the reverse proxy. |
| **VRAM** | Video RAM — dedicated memory on a GPU; tracked here for AI workload right-sizing decisions. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from initial letters (e.g., CPU, RAM, GPU). |
| **Hub-and-Spoke** | A network topology where all agents (spokes) report to a central server (hub), simplifying collection and management. |
| **Rolling Average** | A statistical mean computed over a sliding time window (here, 30 seconds), smoothing out instantaneous spikes. |
| **Stdlib-only** | Python code using only the standard library — no third-party packages — minimizing dependencies and attack surface. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:10 AM EST.*
