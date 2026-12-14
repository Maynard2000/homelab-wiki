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

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The `telemetry_payload.py` module in `lab-runner` orchestrates topology-aware telemetry assembly. It pulls from:

- **`INV_JSON`** — node inventory source
- **`THRESH_JSON`** (`telemetry_cfg/thresholds.json`) — scoring thresholds for health evaluation
- **`META_JSON`** (`telemetry_cfg/node_metadata.json`) — per-node role badges, purpose, and expected services
- **`profile_infra.yaml`** (`~/homelab-iac/profile_infra.yaml`) — infrastructure profile defining node services

The `_merged_meta()` function merges static metadata with live service definitions from the Ansible infra profile, ensuring expected-services lists stay current. The `build_topology_json(live)` function assembles the full topology payload, optionally calling `collect_telemetry()` for real-time data or falling back to cached values.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboard |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → `maynard-homelab.dev` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot artifact, ensuring telemetry survives diskless reboots.

### Integration Points

- **Raphael workflows** POST to `/api/events` to annotate time windows with activity labels.
- **Ansible callback plugin** (`homelab-iac`) emits `node_events` rows for deployment and state-change tracking.
- **Grafana** reads `node_metrics` and `node_events` directly from SQLite (read-only) for dashboards and annotation overlays.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads while a write is in progress. |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here via quirk to avoid resets. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard. |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless node provisioning. |
| **LBU** | Alpine Linux's `lbu` (lbu = "local backup utility") — manages the persistent overlay on diskless Alpine systems. |
| **VRAM** | Video RAM — dedicated memory on a GPU, tracked for AI workload sizing. |
| **TLA** | Three-Letter Acronym — shorthand abbreviation like CPU, RAM, GPU. |
| **Hub-and-Spoke** | A topology where all agents (spokes) report to a central server (hub). |
| **Rolling Average** | A metric computed over a sliding time window (here, 30 seconds) to smooth out spikes. |
| **Stdlib-only** | Using only Python's standard library with no third-party dependencies. |
| **Caddy** | A web server acting as a reverse proxy, providing TLS termination and routing. |
| **SQLite** | A self-contained, file-based relational database engine requiring no separate server process. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:02 AM EST.*
