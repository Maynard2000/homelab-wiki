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

Each node runs a lightweight Python agent that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second windows before being POSTed to the collector at `:8091`.

### Telemetry Server & Collector API

The server on `infra-pi-01` exposes a REST API at `/telemetry-api/*`:

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series metrics |
| `POST` | `/api/inventory` | Upsert static hardware specs |
| `POST` | `/api/ingest` | Insert 30s averaged metric |
| `POST` | `/api/events` | Record activity annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` contains three tables:

- **`node_inventory`**: Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours.
- **`node_metrics`**: 30-second rolling averages including `cpu_pct`, `cpu_mhz`, `ram_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `throttled`, `top_cpu_proc`, and `top_mem_proc`.
- **`node_events`**: Activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations.

### Payload Builder (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` orchestrates topology-aware telemetry. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, producing a unified view of each node's role badge, purpose, and expected services. Key functions:

- `_merged_meta()` — combines static metadata JSON with live Ansible-defined services from `profile_infra.yaml`.
- `build_topology_json(live)` — reads the inventory JSON, applies thresholds from `telemetry_cfg/thresholds.json`, and optionally collects live utilization probes via `collect_live_util` and `collect_telemetry`.

Configuration files live under `telemetry_cfg/`:

| File | Role |
|------|------|
| `thresholds.json` | Alert/scoring thresholds per metric |
| `node_metadata.json` | Role badges, purposes, expected services |

## Deployment & Wiring

### Ports & Network

| Service | Host | Port |
|---------|------|------|
| Telemetry Server | `infra-pi-01` (`192.168.1.110`) | `:8091` |
| Grafana | `infra-pi-01` | `:3000` |
| Caddy Proxy | `192.168.1.2` | `:443` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot artifact, ensuring telemetry survives diskless reboots.

### Integration Points

- **Ansible Callback Plugin**: The `homelab-iac` project emits `POST /api/events` annotations during playbook runs, giving Grafana timeline context for deployments and maintenance windows.
- **Raphael Workflows**: The `REFRESH SPECS` command calls `GET /api/nodes/<id>` to pull current hardware inventory for AI right-sizing decisions.
- **Live Probing**: `lab-runner` imports `collect_live_util` and `collect_telemetry` from `topology.py` for on-demand real-time snapshots beyond the 30-second agent cadence.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here to avoid resets |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless nodes |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages persistent overlay on diskless systems |
| **VRAM** | Video RAM — dedicated memory on a GPU |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric |
| **TLA** | Three-Letter Acronym — shorthand term used throughout this wiki |
| **SQLite** | A self-contained, file-based relational database engine requiring no separate server process |
| **Caddy** | A web server acting as reverse proxy, handling TLS termination for `maynard-homelab.dev` |
| **Grafana** | Open-source dashboard platform visualizing time-series data from the telemetry database |
| **frser-sqlite-datasource** | A Grafana plugin enabling direct SQL queries against SQLite databases |

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:41 PM EST.*
