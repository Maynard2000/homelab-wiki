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

The server on `infra-pi-01` listens on port `8091` and exposes a REST API under `/telemetry-api/*`:

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series metric rows |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change annotation |

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

Three tables structure the data:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Lightweight activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Payload Assembly (`telemetry_payload.py`)

The `lab-runner` telemetry payload module merges data from multiple sources:

- **`telemetry_cfg/thresholds.json`** — Metric thresholds for health scoring.
- **`telemetry_cfg/node_metadata.json`** — Per-node role badges, purpose descriptions, and expected services.
- **`profile_infra.yaml`** (from `homelab-iac`) — Infrastructure profile defining nodes and their declared services. The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto `node_metadata.json`, ensuring expected-services lists stay in sync with IaC.
- **`topology.py`** — Provides `INV_JSON` (inventory) and `collect_telemetry()` for live metric gathering.
- **`eval_thresholds.py`** — Scores individual metrics and computes overall node health.
- **`hw_profile_loader.py`** — Loads hardware specification profiles.
- **`live_util_probe.py`** — Collects live utilization data.

The `build_topology_json(live=False)` function assembles a full topology snapshot by reading the inventory JSON, applying thresholds, merging metadata, and optionally pulling live telemetry.

## Deployment & Wiring

### Ports & Network

| Host | Port | Service |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | `8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `3000` | Grafana dashboard |
| Caddy (`192.168.1.2`) | `443` | Reverse proxy → Grafana |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

### Integration Points

- **Raphael** uses `GET /api/nodes/<id>` for `REFRESH SPECS` commands and `POST /api/events` to annotate state changes.
- **Ansible** (`homelab-iac`) emits events via a callback plugin, populating `node_events` for Grafana annotation overlays.
- **Grafana** reads `node_metrics` and `node_events` directly from SQLite (read-only) using the `frser-sqlite-datasource` plugin, enabling time-series dashboards and event annotations without an intermediate database.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without locking conflicts. |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI (serial numbers, board info). |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here via quirk to avoid xHCI resets on the ASMedia bridge. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless nodes to load their OS. |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless Alpine systems. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput. |
| **VRAM** | Video RAM — dedicated memory on a GPU, tracked here for AI workload sizing. |
| **TLA** | Three-Letter Acronym — the shorthand terms defined in this section. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:12 PM EST.*
