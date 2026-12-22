# homelab-telemetry

## Purpose & Architecture

The `homelab-telemetry` project is a lightweight, zero-dependency telemetry pipeline built for workload correlation and AI right-sizing across a mixed fleet of x86 Ubuntu nodes, NVIDIA Jetson boards, and diskless Alpine Raspberry Pis. It collects hardware metrics, stores them in a SQLite WAL-mode database, and surfaces them through Grafana dashboards accessible at `https://maynard-homelab.dev`.

### Architecture Overview

The system follows a three-tier hub-and-spoke model:

1. **Telemetry Agents** run on every cluster node as a Python stdlib-only service. They sample system metrics at 2-second intervals and emit 30-second rolling averages via [HTTP](/glossary#http) POST to the central collector.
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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are coalesced into 30-second rolling averages before being POSTed to the collector at `:8091`.

### Telemetry Payload Builder (`telemetry_payload.py`)

The payload builder lives in `lab-runner/telemetry_payload.py` and orchestrates data collection by pulling from several sources:

| Source | Path | Purpose |
|:---|:---|:---|
| Inventory | `INV_JSON` | Node list & hardware specs |
| Thresholds | `telemetry_cfg/thresholds.json` | Alert thresholds |
| Metadata | `telemetry_cfg/node_metadata.json` | Role badges, purpose |
| Infra YAML | `~/homelab-iac/profile_infra.yaml` | Service definitions |

The `_merged_meta()` function merges static `node_metadata.json` with live service definitions from `profile_infra.yaml`, ensuring each node carries an accurate `role_badge`, `purpose`, and `expected_services` list. The `build_topology_json(live)` function assembles the full topology payload, optionally invoking `collect_live_util` for real-time utilization probes.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

Three tables form the database:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Collector API (`:8091`)

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | All enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series metric rows |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change span |

## Deployment & Wiring

### Ports & Network

| Host | Port | Service |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboards |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → Grafana |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot artifact, ensuring telemetry survives diskless reboots.

### Integration Points

- **Raphael** queries `/api/nodes/<id>` for hardware specs during `REFRESH SPECS` workflows and writes to `/api/events` for annotation spans.
- **Ansible callback plugin** (`homelab-iac`) emits events to `/api/events` for deployment timeline correlation.
- **Grafana** reads `node_metrics` and `node_events` directly from SQLite via the `frser-sqlite-datasource` plugin — no intermediate API layer needed for dashboards.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads while a write is in progress, critical for a single-file DB serving both ingestion and Grafana queries. |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI, used to populate `node_inventory`. |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain USB-to-SATA bridges; disabled via kernel quirk on `infra-pi-01`. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard; VL805 is a common chip whose resets are mitigated by the UAS quirk. |
| **PXE** | Preboot Execution Environment — network boot protocol used by diskless Alpine Pis to load their OS and telemetry overlay. |
| **LBU** | Alpine Linux's `lbu` (lbu = "lbu package") — the diskless profile tool that commits local changes into a persistent overlay archive. |
| **VRAM** | Video RAM — dedicated GPU memory; tracked as `vram_pct` for AI workload right-sizing decisions. |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric stored as `disk_iops` in `node_metrics`. |
| **TLA** | Three-Letter Acronym — shorthand abbreviations for technologies or protocols (e.g., WAL, DMI, PXE). |
| **Rolling Average** | A statistical mean computed over a sliding time window (here,

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:14 AM EST.*
