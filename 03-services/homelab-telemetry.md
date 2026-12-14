# homelab-telemetry

## Purpose & Architecture

The `homelab-telemetry` project is a lightweight, zero-dependency telemetry pipeline designed for workload correlation and AI right-sizing across a mixed fleet of x86 Ubuntu nodes, NVIDIA Jetson boards, and diskless Alpine Raspberry Pis. It collects hardware metrics, stores them in a SQLite WAL-mode database, and surfaces them through Grafana dashboards accessible at `https://maynard-homelab.dev`.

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

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:------|:---------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling. |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + latest hardware inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch hardware inventory for a single node |
| `GET` | `/api/series?mins=60` | Query recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory for a node |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity or state-change annotation span |

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The payload builder merges data from multiple sources:

- **`telemetry_cfg/thresholds.json`** — scoring thresholds for metric evaluation.
- **`telemetry_cfg/node_metadata.json`** — per-node role badges, purpose descriptions, and expected services.
- **`homelab-iac/profile_infra.yaml`** — infrastructure profile defining nodes and their declared services; merged into metadata at runtime via `_merged_meta()`.
- **`topology.py`** — provides `INV_JSON` path and `collect_telemetry()` for live or cached metric collection.
- **`eval_thresholds.py`** — `score_metric()` and `compute_node_health()` for health scoring.
- **`hw_profile_loader.py`** — `load_hw_specs()` for hardware specification lookup.
- **`live_util_probe.py`** — `collect_live_util()` for on-demand utilization probing.

The `build_topology_json(live=False)` function assembles the full topology payload, iterating inventory nodes, applying thresholds, and merging metadata.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|:--------|:-----|:-----|
| Telemetry Collector API | `8091` | `infra-pi-01` (`192.168.1.110`) |
| Grafana | `3000` | `infra-pi-01` (`192.168.1.110`) |
| Caddy Reverse Proxy | `443` | `192.168.1.2` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive at `/opt/infra/pxe/`.

### Integration Points

- **Raphael** posts events via `POST /api/events` for workflow annotations.
- **Ansible callback plugin** (`homelab-iac`) emits state-change events for Grafana annotation overlays.
- **Grafana** reads `node_metrics` and `node_events` directly from SQLite (read-only) for dashboard rendering and annotation panels.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journaling mode that allows concurrent reads while a write is in progress, improving performance for read-heavy workloads. |
| **DMI** | Desktop Management Interface — a standard for reporting hardware information (motherboard, BIOS, memory slots) via `dmidecode`. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here via quirk to avoid xHCI controller resets. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard; the VL805 chip on Raspberry Pi implements this. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless Alpine Pis to load their OS image. |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless Alpine installations. |
| **VRAM** | Video RAM — dedicated memory on a GPU; monitored for AI workload right-sizing. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three characters (e.g., CPU, RAM). |
| **Hub-and-Spoke** | A network topology where all agents (spokes) communicate with a central server (hub), simplifying collection and management. |
| **Rolling Average** | A statistical mean computed over a sliding time window (here, 30 seconds), smoothing out bursty metrics. |
| **Caddy** | A web server acting as a reverse proxy, terminating TLS and forwarding requests to Grafana. |
| **frser-s

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:46 AM EST.*
