# homelab-telemetry

## Purpose & Architecture

The `homelab-telemetry` project is a lightweight, zero-dependency telemetry pipeline built for workload correlation and AI right-sizing across a mixed fleet of x86 Ubuntu nodes, NVIDIA Jetson boards, and diskless Alpine Raspberry Pis. It collects hardware metrics, stores them in a SQLite WAL-mode database, and surfaces them through Grafana dashboards accessible at `https://maynard-homelab.dev`.

### Architecture Overview

The system follows a three-tier [hub-and-spoke](/glossary#hub-and-spoke) model:

1. **Telemetry Agents** run on every cluster node as a Python [stdlib-only](/glossary#stdlib-only) service. They sample system metrics at 2-second intervals and emit 30-second rolling averages via HTTP POST to the central collector.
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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals, then emits a 30-second rolling average to the collector's `POST /api/ingest` endpoint.

### Telemetry Payload Builder

The `telemetry_payload.py` script in `lab-runner` assembles topology-aware telemetry snapshots. It merges data from multiple sources:

| Source | Path | Role |
|:---|:---|:---|
| Inventory JSON | `INV_JSON` | Node list & hardware specs |
| Thresholds | `telemetry_cfg/thresholds.json` | Alert thresholds |
| Node metadata | `telemetry_cfg/node_metadata.json` | Roles, purposes |
| Infra YAML | `~/homelab-iac/profile_infra.yaml` | Service definitions |

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto node metadata, ensuring each node's `expected_services` list reflects the live Ansible-defined state. The `build_topology_json()` function produces a full topology snapshot, optionally including live utilization probes via `collect_live_util`.

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses three tables:

| Table | Contents |
|:---|:---|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds); upserted on boot and every 6 hours |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc` |
| `node_events` | Activity/state-change spans (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) for Grafana annotations and AI time-window labeling |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | All enrolled nodes + latest inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change annotation |

## Deployment & Wiring

### Ports & Network

| Host | Port | Service |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboard |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → `maynard-homelab.dev` |

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`):** The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence:** Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE-booted Alpine image, ensuring telemetry state survives reboots on diskless nodes.

### Integration Points

- **Raphael workflows** emit events via `POST /api/events` for annotation spans and invoke `GET /api/nodes/<node_id>` during `REFRESH SPECS` operations.
- **Ansible callback plugin** (`homelab-iac`) records state-change events into `node_events` for Grafana annotation overlays.
- **`telemetry_payload.py`** pulls live telemetry via `collect_telemetry()` and scores metrics against thresholds using `eval_thresholds.score_metric` and `compute_node_health`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here to avoid xHCI resets |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless Alpine nodes |
| **LBU** | Alpine's `lbu` (Local Backup Utility) — manages persistent overlay packages on diskless Alpine systems |
| **stdlib-only** | Python code using only the standard library with no external pip dependencies |
| **VRAM** | Video RAM — dedicated memory on a GPU |
| **DMI/device-tree** | Methods for enumerating hardware: DMI on x86, device-tree on ARM/SBC platforms |
| **Rolling average** | A metric computed over a sliding time window (here, 30 seconds) to smooth spikes |
| **Annotation span** | A time-bounded event recorded in `node_events` for correlating system activity with metric changes |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:59 AM EST.*
