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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, [GPU](/glossary#gpu) utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second rolling windows before being POSTed to the collector.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:------|:---------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, NIC speeds); upserted on boot and every 6 hours |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `ram_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc` |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) for Grafana annotations and AI time-window labeling |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + latest inventory JSON |
| `GET` | `/api/series?mins=60` | Query recent time-series rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert a 30s averaged metric sample |
| `POST` | `/api/events` | Record an activity/state-change annotation span |

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The payload builder merges data from multiple sources:

- **`telemetry_cfg/thresholds.json`** — alert thresholds for scoring metrics.
- **`telemetry_cfg/node_metadata.json`** — per-node role badges, purpose, and expected services.
- **`homelab-iac/profile_infra.yaml`** — infrastructure profile defining node services; merged into metadata via `_merged_meta()`.
- **`topology.py`** — provides `INV_JSON` path and `collect_telemetry()` for live data gathering.
- **`eval_thresholds.py`** — loads thresholds, scores individual metrics, and computes overall node health.
- **`hw_profile_loader.py`** — loads hardware specification profiles.
- **`live_util_probe.py`** — collects live utilization data on demand.

The `build_topology_json(live=False)` function assembles the full topology payload by reading the inventory JSON, applying thresholds, merging metadata, and optionally collecting live telemetry.

## Deployment & Wiring

### Ports & Services

| Host | Service | Port |
|:-----|:--------|:-----|
| `infra-pi-01` (`192.168.1.110`) | Telemetry collector API | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana dashboards | `:3000` |
| `192.168.1.2` | Caddy reverse proxy | `:443` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

### Integration Points

- **Raphael workflows** emit events via `POST /api/events` for annotation spans.
- **Ansible callback plugin** (`homelab-iac`) records state-change markers into `node_events`.
- **Raphael `REFRESH SPECS`** command calls `GET /api/nodes/<node_id>` to fetch hardware inventory for right-sizing decisions.
- **Grafana** reads SQLite directly (read-only) through the `frser-sqlite-datasource` plugin—no intermediate API layer needed for dashboards.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, preventing lock contention between the collector and Grafana. |
| **DMI** | Desktop Management Interface — firmware data source exposing hardware details (motherboard, RAM slots, system serial) via `dmidecode`. |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain USB-to-SATA bridges; disabled here via kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard; VL805 is a common chip on Raspberry Pi USB controllers. |
| **PXE** | Preboot Execution Environment — network boot protocol used by diskless Alpine Pis to load their OS image. |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless Alpine systems. |
| **VRAM** | Video RAM — dedicated memory on a GPU; tracked here for AI workload right-sizing. |
| **GPU %** | GPU utilization percentage — fraction of GPU compute capacity in use during the sampling window. |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric indicating storage load. |
| **stdlib-only** | Python programs using only the standard library with no external pip dependencies, ensuring zero-install deployment on minimal nodes. |
| **Rolling average** | A metric computed over a sliding time window (here 30 seconds) that smooths out instantaneous spikes. |
| **Hub-and-spoke** | A topology where all agents (spokes) send data to a central server (hub), simplifying collection and storage. |
| **frser-sqlite-datasource** |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:55 AM EST.*
