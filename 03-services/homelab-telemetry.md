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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals. Every 30 seconds it computes rolling averages and POSTs them to the collector at `/api/ingest`.

### Telemetry Payload Builder

The `telemetry_payload.py` module orchestrates topology-aware metric assembly. It pulls from multiple sources:

| Source | Path | Role |
|:---|:---|:---|
| Inventory | `INV_JSON` | Node list & hardware specs |
| Thresholds | `telemetry_cfg/thresholds.json` | Alert boundaries |
| Node metadata | `telemetry_cfg/node_metadata.json` | Roles & services |
| Infra profile | `~/homelab-iac/profile_infra.yaml` | Service definitions |

The `_merged_meta()` function merges static `node_metadata.json` with live service definitions from `profile_infra.yaml`, ensuring each node carries an accurate `role_badge`, `purpose`, and `expected_services` list. The `build_topology_json()` function assembles the full topology payload, optionally collecting live utilization probes via `collect_live_util`.

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses three tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Collector API (`:8091`)

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | All enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series across nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state annotation |

## Deployment & Wiring

### Ports & Services

| Hostname | IP | Service | Port |
|:---|:---|:---|:---|
| `infra-pi-01` | `192.168.1.110` | telemetry-server | `:8091` |
| `infra-pi-01` | `192.168.1.110` | Grafana | `:3000` |
| Caddy proxy | `192.168.1.2` | Reverse proxy | `:443` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot image, ensuring telemetry survives diskless reboots.

### Integration Points

- **Raphael workflows** POST to `/api/events` to annotate maintenance windows and state changes.
- **Ansible callback plugin** (`homelab-iac`) emits events for playbook runs, enabling Grafana annotation overlays.
- **Raphael `REFRESH SPECS`** command calls `GET /api/nodes/<node_id>` to pull current hardware inventory for AI right-sizing decisions.
- **Grafana** reads `node_metrics` and `node_events` directly via the `frser-sqlite-datasource` plugin—no intermediate API layer needed for dashboards.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes without locking the database. |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI (serial numbers, board info). |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here via quirks to avoid xHCI resets. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard. |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless Alpine nodes. |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless/alpine systems. |
| **VRAM** | Video RAM — dedicated memory on a GPU, tracked here for AI workload sizing. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput. |
| **TLA** | Three-Letter Acronym — a shorthand term formed from initial letters (e.g., RAM, CPU). |
| **Rolling Average** | A statistical mean computed over a sliding time window (here, 30 seconds) to smooth out instantaneous spikes. |
| **Hub-and-Spoke** | A topology where all agents (spokes) report to a central server (hub), simplifying collection and storage. |
| **Stdlib-only** | Python code using only the standard library—no third-party pip packages—re

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:13 PM EST.*
