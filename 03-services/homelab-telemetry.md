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

The server listens on port `8091` and exposes a REST-style API:

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | All enrolled nodes + inventory |
| `GET` | `/api/series?mins=60` | Recent time-series rows |
| `POST` | `/api/inventory` | Upsert hardware inventory |
| `POST` | `/api/ingest` | Insert 30s metric sample |
| `POST` | `/api/events` | Record activity annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` contains three core tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages including `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, and `top_mem_proc`.
- **`node_events`** — Lightweight activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Payload Assembly (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` orchestrates topology-aware telemetry payloads. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, scoring metrics against thresholds in `telemetry_cfg/thresholds.json`. The `_merged_meta()` function enriches each node entry with `role_badge`, `purpose`, and `expected_services` derived from the infrastructure profile's defined service units.

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|------|------|---------|
| `infra-pi-01` (`192.168.1.110`) | `8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `3000` | Grafana dashboards |
| Caddy (`192.168.1.2`) | `443` | Reverse proxy → Grafana |

### Key Paths

- **Database**: `/mnt/telemetry-data/telemetry.db` (SQLite WAL mode)
- **Agent install**: `/opt/homelab-telemetry` (persisted via Alpine `lbu`)
- **PXE cmdline**: `/opt/infra/pxe/cmdline.txt` (USB quirk flag)
- **Config files**: `lab-runner/telemetry_cfg/thresholds.json`, `node_metadata.json`
- **Infra profile**: `~/homelab-iac/profile_infra.yaml`

### Data Flow

1. Agent samples at 2s → averages over 30s window → `POST /api/ingest` to `:8091`.
2. Server writes to `node_metrics` table in WAL mode.
3. Inventory upserted on boot + every 6h via `POST /api/inventory`.
4. Raphael and Ansible emit annotations via `POST /api/events`.
5. Grafana queries SQLite directly (read-only) for dashboard rendering.
6. Caddy terminates TLS at `maynard-homelab.dev` and proxies to Grafana `:3000`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — standardized hardware identification data |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain bridge chips |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless nodes |
| **lbu** | Alpine's `lbu` (Local Backup Utility) — persists overlay changes to disk |
| **VRAM** | Video RAM — dedicated memory on a GPU |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS connections |
| **REST** | Representational State Transfer — an architectural style for API design |
| **TLA** | Three-Letter Acronym — shorthand abbreviation (e.g., CPU, RAM) |
| **Hub-and-spoke** | Network topology where all agents report to a central server |
| **Rolling average** | A statistical mean over a sliding time window, smoothing spikes |
| **Ansible callback plugin** | A plugin that hooks into Ansible's execution to emit events externally |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:20 PM EST.*
