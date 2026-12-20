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

### Telemetry Payload Builder

The `telemetry_payload.py` module in `lab-runner` orchestrates topology-aware telemetry assembly. It merges data from several sources:

- **`INV_JSON`** — node inventory from the topology module.
- **`thresholds.json`** (`telemetry_cfg/`) — scoring thresholds for metric evaluation.
- **`node_metadata.json`** (`telemetry_cfg/`) — per-node role badges, purpose strings, and expected services.
- **`profile_infra.yaml`** (`~/homelab-iac/`) — infrastructure profile that augments node metadata with defined services.

The `_merged_meta()` function overlays `profile_infra.yaml` node definitions onto `node_metadata.json`, ensuring each node carries a `role_badge` (defaulting to `WORKER`), a `purpose` string, and a deduplicated `expected_services` list. The `build_topology_json()` function assembles the full topology payload, optionally collecting live telemetry via `collect_live_util`.

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses three tables:

| Table | Contents |
|:--|:--|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling. |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:--|:--|:--|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + latest hardware inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch hardware inventory for a single node |
| `GET` | `/api/series?mins=60` | Query recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory for a node |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity or state-change annotation span |

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|:--|:--|:--|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana (read-only SQLite) |
| `192.168.1.2` | `:443` | Caddy reverse proxy → Grafana |

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`):** The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence:** Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot image, ensuring telemetry state survives diskless reboots.

### Key File Paths

| Path | Role |
|:--|:--|
| `/mnt/telemetry-data/telemetry.db` | SQLite WAL-mode database |
| `/opt/homelab-telemetry` | Telemetry agent installation on nodes |
| `telemetry_cfg/thresholds.json` | Metric scoring thresholds |
| `telemetry_cfg/node_metadata.json` | Per-node role and service metadata |
| `~/homelab-iac/profile_infra.yaml` | Infrastructure profile (node/service definitions) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:--|:--|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, improving throughput for telemetry workloads. |
| **DMI** | Desktop Management Interface — a standard for reporting hardware information (manufacturer, serial, BIOS) exposed by the system firmware. |
| **UAS** | USB Attached SCSI — a protocol that enables command queuing over USB but can cause instability on certain bridge chips; disabled here via a kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard; VL805 is a common Raspberry Pi USB controller chip. |
| **PXE** | Preboot Execution Environment — a protocol for booting a machine over the network, used here for diskless Alpine Pi nodes. |
| **LBU** | Alpine Linux's `lbu` (lbu = "Local Backup Utility") — a tool for managing persistent configuration overlays on diskless Alpine installations. |
| **VRAM** | Video RAM — dedicated memory on a GPU; tracked here to monitor AI workload memory pressure. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput used to characterize disk performance under load. |
| **Caddy** | A web server acting as a reverse proxy, terminating TLS and forwarding requests from `maynard-homelab.dev` to Grafana on port 3000

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:24 AM EST.*
