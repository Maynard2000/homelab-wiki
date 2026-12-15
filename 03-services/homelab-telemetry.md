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

Each node runs a lightweight Python agent that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second windows before being POSTed to the collector at `:8091/api/ingest`.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:---|:---|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling. |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + latest hardware inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch hardware inventory for a single node |
| `GET` | `/api/series?mins=60` | Query recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory for a node |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity or state-change annotation span |

### Topology & Payload Builder (`lab-runner/telemetry_payload.py`)

The `telemetry_payload.py` script in `lab-runner` assembles topology-aware telemetry payloads. It merges data from multiple sources:

- **`INV_JSON`** — node inventory from the topology module.
- **`thresholds.json`** (`telemetry_cfg/thresholds.json`) — alert thresholds used by `eval_thresholds` for scoring metrics and computing node health.
- **`node_metadata.json`** (`telemetry_cfg/node_metadata.json`) — per-node role badges, purpose descriptions, and expected services.
- **`profile_infra.yaml`** (`~/homelab-iac/profile_infra.yaml`) — infrastructure profile that augments node metadata with defined services from the Ansible inventory.

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto `node_metadata.json`, ensuring expected-services lists stay in sync with declared infrastructure. The `build_topology_json(live=False)` function produces a full topology snapshot; when `live=True`, it calls `collect_telemetry()` for real-time data.

## Deployment & Wiring

### Ports & Endpoints

| Host | Port | Service |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | `8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `3000` | Grafana dashboard |
| `192.168.1.2` | `443` | Caddy reverse proxy → Grafana |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive at `/opt/infra/pxe/`.

### Grafana Integration

Grafana reads directly from the SQLite database using the `frser-sqlite-datasource` plugin (no intermediate data source needed). The Caddy reverse proxy at `192.168.1.2` terminates TLS for `https://maynard-homelab.dev` and forwards to Grafana on `:3000`.

### Ansible & Raphael Integration

The `homelab-iac` Ansible callback plugin emits events to `POST /api/events`, enabling Grafana annotation overlays during deployments. Raphael workflows also use the events API for AI time-window labeling and workload correlation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, improving performance for read-heavy workloads. |
| **DMI** | Desktop Management Interface — standard for reporting hardware information (motherboard, BIOS, memory slots) via `dmidecode`. |
| **UAS** | USB Attached SCSI — a protocol enabling higher USB storage throughput; disabled here via quirks to avoid xHCI resets. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard; VL805 is a common chip that can reset under UAS load. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless Alpine Pis to load their OS overlay. |
| **LBU** | Alpine Linux's `lbu` (lbu = "local backup utility") — manages the diskless overlay, persisting config and packages across reboots. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using exactly three letters (e.g., WAL, DMI, PXE). |
| **VRAM** | Video RAM — dedicated memory on a GPU, tracked here for AI workload right-sizing. |
| **Caddy** | A web server acting as reverse proxy and TLS terminator

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:59 PM EST.*
