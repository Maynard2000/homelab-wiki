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

### Telemetry Payload Builder (`telemetry_payload.py`)

The `lab-runner` project's `telemetry_payload.py` script assembles topology-aware telemetry payloads by merging several data sources:

| Source | Path | Role |
|:---|:---|:---|
| Inventory | `INV_JSON` | Node list & hardware specs |
| Thresholds | `telemetry_cfg/thresholds.json` | Alert thresholds |
| Node metadata | `telemetry_cfg/node_metadata.json` | Roles, purpose |
| Infra profile | `~/homelab-iac/profile_infra.yaml` | Service definitions |

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto `node_metadata.json`, ensuring each node's `expected_services` list reflects the live Ansible-defined state. The `build_topology_json()` function produces a full topology snapshot, optionally including live utilization probes via `collect_live_util`.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

Three tables form the database:

| Table | Contents |
|:---|:---|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds); upserted on boot and every 6 hours |
| `node_metrics` | 30-second rolling averages (`cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`) |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling |

### Collector API (`:8091`)

The telemetry server exposes a REST API under `/telemetry-api/*`:

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + latest inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch hardware inventory for one node |
| `GET` | `/api/series?mins=60` | Query recent time-series rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity/state-change annotation span |

## Deployment & Wiring

### Ports & Network

| Hostname (`IP`) | Service | Port |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | Telemetry server | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `:3000` |
| Caddy proxy (`192.168.1.2`) | Reverse proxy | `:443` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

### Integration Points

- **Raphael workflows** POST to `/api/events` to annotate deployment windows and state changes.
- **`homelab-iac` Ansible callback plugin** emits events for Grafana annotations, linking infrastructure changes to metric timelines.
- **Grafana** reads SQLite directly (no intermediate API layer), keeping the dashboard lightweight and avoiding additional network hops.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without locking the entire database. |
| **DMI** | Desktop Management Interface — standardized hardware identification data (manufacturer, serial, BIOS info) exposed by the motherboard. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here via quirk to avoid xHCI controller resets. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard. |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless node provisioning. |
| **LBU** | Alpine Linux's `lbu` (lbu = "Local Backup Utility") — manages the persistent overlay on diskless Alpine systems. |
| **VRAM** | Video RAM — memory allocated on the GPU for framebuffers, compute buffers, or model weights. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput. |
| **TLA** | Three-Letter Acronym — a shorthand term formed from the initial letters of a phrase. |
| **Hub-and-spoke** | A network topology where all agents (spokes) communicate with a central server (hub) rather than peer-to-peer. |
| **Rolling average** | A statistical mean calculated over a sliding time window (here, 30 seconds) to smooth out instantaneous spikes. |
| **Stdlib-only** | Python code that uses only the standard library — no third-party packages installed via pip. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:07 PM EST.*
