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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second rolling windows before being POSTed to the collector at `:8091`.

### Telemetry Server & Collector API

The server on `infra-pi-01` exposes a REST API on port `8091` under `/telemetry-api/*`:

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series metric rows |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses WAL mode and contains three tables:

| Table | Contents |
|:---|:---|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds); upserted on boot + every 6h |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc` |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) for Grafana annotations and AI time-window labeling |

### Payload Construction (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` builds topology-aware telemetry payloads. It merges data from multiple sources:

- **`telemetry_cfg/thresholds.json`** — metric scoring thresholds
- **`telemetry_cfg/node_metadata.json`** — per-node role badges, purpose, and expected services
- **`homelab-iac/profile_infra.yaml`** — infrastructure profile defining nodes and their declared services
- **`INV_JSON`** (topology inventory) — node list from the cluster inventory

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto `node_metadata.json`, ensuring expected services stay in sync with Ansible-defined state. The `build_topology_json()` function assembles the full topology payload, optionally including live telemetry via `collect_telemetry()` and live utilization probes via `collect_live_util()`.

## Deployment & Wiring

### Ports & Network

| Host | Port | Service |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | `8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `3000` | Grafana (read-only SQLite) |
| Caddy (`192.168.1.2`) | `443` | Reverse proxy → `maynard-homelab.dev` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot image at `/opt/infra/pxe/`.

### Integration Points

- **Raphael workflows** emit events via `POST /api/events` for Grafana annotation spans.
- **Ansible callback plugin** (`homelab-iac`) records state-change markers into `node_events`.
- **Raphael `REFRESH SPECS`** command calls `GET /api/nodes/<node_id>` to pull current hardware inventory.
- **`lab-runner`** uses `telemetry_payload.py` to build topology JSON combining inventory, thresholds, metadata, and live probes for AI right-sizing analysis.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads while a write is in progress, critical for a server that ingests every 30s while Grafana queries simultaneously. |
| **DMI** | Desktop Management Interface — standardized hardware identification data (manufacturer, serial, board info) exposed by the BIOS/UEFI. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here via quirk because the ASMedia bridge causes resets under sustained write load. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3.x host controller standard; VL805 is the specific chip on Raspberry Pi 4/5. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless Alpine Pis to load their OS image. |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages the persistent overlay layer on diskless/alpine-virt systems. |
| **VRAM** | Video RAM — dedicated memory on a GPU; tracked here for AI workload right-sizing decisions. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput used to characterize disk performance. |
| **mSATA** | mini-SATA — a compact form-factor SATA interface used here via a USB bridge adapter on `infra-pi-01`. |
| **Rolling Average** | A statistical window that continuously averages the last N samples (here,

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:10 PM EST.*
