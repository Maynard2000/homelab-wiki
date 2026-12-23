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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals. Every 30 seconds it computes rolling averages and POSTs a single JSON payload to the collector's `/api/ingest` endpoint. The agent also upserts static hardware inventory (DMI/device-tree specs, CPU topology, RAM slot part numbers, block devices, NIC link speeds) on boot and every 6 hours via `/api/inventory`.

### Telemetry Server & Collector API

The server listens on port `8091` and exposes the following endpoints:

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | All enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series across nodes |
| `POST` | `/api/inventory` | Upsert static hardware specs |
| `POST` | `/api/ingest` | Insert 30s averaged metric |
| `POST` | `/api/events` | Record activity annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses WAL mode and contains three tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI, device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Lightweight activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Grafana Dashboard

The "Homelab Command Center" dashboard (`homelab-command-center.json`) reads from the SQLite database via the `frser-sqlite-datasource` plugin and visualizes fleet-wide CPU, memory, GPU, power, and thermal trends alongside event annotations.

### External Integrations

The `lab-runner` telemetry payload module (`telemetry_payload.py`) consumes live telemetry data alongside topology inventory (`INV_JSON`), threshold configurations (`telemetry_cfg/thresholds.json`), and node metadata (`telemetry_cfg/node_metadata.json`). It merges node metadata from `homelab-iac/profile_infra.yaml` to enrich topology views with role badges, purpose descriptions, and expected services per node.

## Deployment & Wiring

### Ports & Network

| Host | Port | Service |
|------|------|---------|
| `infra-pi-01` (`192.168.1.110`) | `8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `3000` | Grafana (read-only) |
| Caddy (`192.168.1.2`) | `443` | Reverse proxy → Grafana |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive at `/opt/infra/pxe/`.

### Data Flow

1. Agents POST metrics every 30 seconds to `http://192.168.1.110:8091/api/ingest`.
2. Agents POST hardware inventory on boot and every 6 hours to `/api/inventory`.
3. Raphael and Ansible workflows POST event annotations to `/api/events`.
4. Grafana queries `telemetry.db` directly for dashboard rendering.
5. `lab-runner` pulls live telemetry via `collect_telemetry()` for health scoring and node evaluation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, preventing lock contention. |
| **DMI** | Desktop Management Interface — standardized hardware identification data (manufacturer, model, serial) exposed by the BIOS/UEFI. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB for faster storage; disabled here via kernel quirk to avoid resets. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard (Intel VL805 is a common chip). |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless Alpine Pis to load their OS image. |
| **lbu** | Alpine's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless Alpine installations. |
| **VRAM** | Video RAM — dedicated memory on a GPU; tracked here for AI workload right-sizing decisions. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput used to characterize disk performance. |
| **stdlib** | Python Standard Library — the built-in modules shipped with Python; "stdlib-only" means no third-party pip packages required. |
| **Rolling Average** | A statistical mean computed over a sliding time window (here, 30 seconds) to smooth out instantaneous spikes. |
| **Hub-and-Spoke** | A network topology where all nodes (spokes) communicate through a

---
*Curated by Raphael from Git + RAG on 2026-12-23 12:15 AM EST.*
