# homelab-telemetry

## Purpose & Architecture

The `homelab-telemetry` project is a lightweight, zero-dependency telemetry pipeline built for workload correlation and AI right-sizing across a mixed fleet of x86 Ubuntu nodes, NVIDIA Jetson boards, and diskless Alpine Raspberry Pis. It collects hardware metrics, stores them in a SQLite WAL-mode database, and surfaces them through Grafana dashboards accessible at `https://maynard-homelab.dev`.

### Architecture Overview

The system follows a three-tier hub-and-spoke model:

1. **[Telemetry](/glossary#telemetry) Agents** run on every cluster node as a Python stdlib-only service. They sample system metrics at 2-second intervals and emit 30-second rolling averages via HTTP POST to the central collector.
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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals, then emits a 30-second rolling average via `POST /api/ingest`.

### Telemetry Server & Collector API

The server on `infra-pi-01` listens on port `8091` and exposes the following endpoints:

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series across nodes |
| `POST` | `/api/inventory` | Upsert static hardware specs |
| `POST` | `/api/ingest` | Insert 30s averaged metric |
| `POST` | `/api/events` | Record activity annotation span |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses three tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Payload Builder (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` orchestrates topology-aware telemetry payloads. It merges:

- **`telemetry_cfg/thresholds.json`** — Alert thresholds for scoring metrics.
- **`telemetry_cfg/node_metadata.json`** — Per-node role badges, purpose descriptions, and expected services.
- **`profile_infra.yaml`** (from `homelab-iac`) — Infrastructure node definitions with declared services, merged into metadata to auto-populate `expected_services`.

The `build_topology_json(live=True)` function collects live telemetry, scores each metric against thresholds, computes node health, and returns a unified topology payload for dashboarding and AI consumption.

## Deployment & Wiring

### Ports & Network

| Host | Port | Role |
|------|------|------|
| `infra-pi-01` (`192.168.1.110`) | `8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `3000` | Grafana dashboard |
| Caddy (`192.168.1.2`) | `443` | TLS reverse proxy |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

### Grafana Integration

Grafana reads the SQLite database directly using the `frser-sqlite-datasource` plugin (no intermediate data source needed). Caddy at `192.168.1.2` terminates TLS and proxies `https://maynard-homelab.dev` to Grafana on `:3000`.

### Ansible & Raphael Integration

The `homelab-iac` Ansible callback plugin emits `POST /api/events` entries during playbook runs, creating annotation spans in `node_events`. Raphael queries these events for AI time-window labeling and workload correlation. The `REFRESH SPECS` workflow calls `GET /api/nodes/<node_id>` to pull current hardware inventory for right-sizing decisions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes without locking the database. |
| **GPU** | Graphics Processing Unit — a specialized processor for parallel compute and graphics rendering. |
| **VRAM** | Video RAM — dedicated memory on a GPU, often monitored for AI workload sizing. |
| **DMI** | Desktop Management Interface — a standard for reporting hardware information (serial numbers, BIOS, memory slots). |
| **UAS** | USB Attached SCSI — a protocol enabling faster USB storage but prone to resets on certain bridge chips. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard. |
| **PXE** | Preboot Execution Environment — a protocol for booting machines over the network without local storage. |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless Alpine systems. |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication (successor to SSL). |
| **stdlib-only** | A Python program using only the standard library with no external pip-installed dependencies. |
| **Rolling Average** | A statistical mean computed over a sliding time window (here, 30 seconds) to smooth out spikes. |
| **Hub-and-Spoke** | A network topology where all agents (spokes) report to a central server (hub). |
| **Ansible Callback Plugin** | A plugin that hooks into Ansible's execution lifecycle to emit events or notifications

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:39 AM EST.*
