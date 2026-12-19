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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second rolling windows before being POSTed to the collector.

### Telemetry Payload Builder

The `telemetry_payload.py` script in `lab-runner` assembles topology-aware telemetry payloads. It merges data from multiple sources:

| Source | Path | Purpose |
|:---|:---|:---|
| Node inventory | `INV_JSON` | Static hardware specs |
| Thresholds | `telemetry_cfg/thresholds.json` | Alert thresholds |
| Node metadata | `telemetry_cfg/node_metadata.json` | Roles & services |
| Infra profile | `~/homelab-iac/profile_infra.yaml` | Service definitions |

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto `node_metadata.json`, ensuring each node's `expected_services` list reflects the live Ansible-defined state. The `build_topology_json()` function produces a full topology snapshot, optionally including live utilization probes via `collect_live_util`.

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
| `GET` | `/api/nodes/<id>` | Single node inventory |
| `GET` | `/api/series?mins=60` | Recent time-series rows |
| `POST` | `/api/inventory` | Upsert hardware inventory |
| `POST` | `/api/ingest` | Insert metric sample |
| `POST` | `/api/events` | Record annotation span |

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboards |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → Grafana |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

### Integration Points

- **Ansible Callback Plugin**: The `homelab-iac` project emits `node_events` rows via `POST /api/events`, enabling Grafana annotation overlays for deployment windows.
- **Raphael Workflows**: The `REFRESH SPECS` command queries `GET /api/nodes/<id>` to pull current hardware inventory for AI right-sizing decisions.
- **Lab Runner**: `telemetry_payload.py` builds enriched topology JSON combining live probes, thresholds, and infra metadata for dashboard consumption.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by firmware |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here for stability |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless nodes |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages diskless overlay persistence |
| **VRAM** | Video RAM — dedicated memory on a GPU |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric |
| **NIC** | Network Interface Controller — physical or virtual network adapter |
| **TLA** | Three-Letter Acronym — shorthand abbreviation for a technical term |
| **Hub-and-spoke** | Architecture where all agents report to a central server (hub) |
| **Rolling average** | A metric computed over a sliding time window (here, 30 seconds) |
| **Annotation span** | A time-bounded event marker used in Grafana to correlate deploys with metrics |

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:36 PM EST.*
