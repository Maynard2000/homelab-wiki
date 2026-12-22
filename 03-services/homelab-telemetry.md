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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals, then emits a 30-second rolling average via HTTP POST to the collector's `/api/ingest` endpoint.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:------|:---------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling. |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + latest hardware inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch hardware inventory for a single node |
| `GET` | `/api/series?mins=60` | Query recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory for a node |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity or state-change annotation span |

### Topology & Payload Assembly

The `lab-runner/telemetry_payload.py` module orchestrates topology-aware payload construction. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, enriching each node entry with `role_badge`, `purpose`, and `expected_services`. The `build_topology_json()` function reads the Ansible inventory (`INV_JSON`), loads scoring thresholds from `telemetry_cfg/thresholds.json`, and optionally collects live utilization probes via `live_util_probe.collect_live_util()` to produce a complete topology snapshot.

### Hardware & Netboot Operational Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot artifact, ensuring telemetry survives diskless reboots.

## Deployment & Wiring

### Ports & Services

| Host | Service | Port |
|:-----|:--------|:-----|
| `infra-pi-01` (`192.168.1.110`) | Telemetry collector API | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana dashboards | `:3000` |
| `192.168.1.2` | Caddy reverse proxy (TLS) | `:443` |

### Data Flow

1. Agents POST to `http://192.168.1.110:8091/api/ingest` every 30 seconds.
2. The collector writes to `/mnt/telemetry-data/telemetry.db` in SQLite WAL mode.
3. Grafana reads the same database file directly (read-only) via the `frser-sqlite-datasource` plugin.
4. Caddy at `192.168.1.2` terminates TLS for `https://maynard-homelab.dev` and proxies to Grafana on `:3000`.

### Ansible & Raphael Integration

The `homelab-iac` Ansible callback plugin emits events to `/api/events`, enabling Grafana annotation overlays for deployment windows. Raphael uses `/api/nodes/<node_id>` for hardware spec refreshes (`REFRESH SPECS` workflow) and `/api/events` to label AI right-sizing time windows with activity context.

### Key File Paths

| Path | Role |
|:-----|:-----|
| `/opt/homelab-telemetry` | Agent & server code on each node |
| `/mnt/telemetry-data/telemetry.db` | SQLite WAL database on `infra-pi-01` |
| `telemetry_cfg/thresholds.json` | Scoring thresholds for node health |
| `telemetry_cfg/node_metadata.json` | Per-node role, purpose, expected services |
| `~/homelab-iac/profile_infra.yaml` | Infra node definitions merged into metadata |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, preventing lock contention. |
| **DMI** | Desktop Management Interface — a standard for reporting hardware information (motherboard, BIOS, memory slots) via `dmidecode`. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here via quirks to avoid xHCI controller resets. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard; the VL805 chip on Pis implements this. |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless Alpine Pi nodes. |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) —

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:14 PM EST.*
