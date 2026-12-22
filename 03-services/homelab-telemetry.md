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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals. Every 30 seconds it computes rolling averages and POSTs them to the collector at `:8091/api/ingest`.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:------|:---------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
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

The `build_topology_json()` function assembles a live topology snapshot by merging:

- **`INV_JSON`** — node inventory from the collector API.
- **`THRESH_JSON`** (`telemetry_cfg/thresholds.json`) — per-metric scoring thresholds.
- **`META_JSON`** (`telemetry_cfg/node_metadata.json`) — role badges, purpose strings, expected services.
- **`profile_infra.yaml`** (`~/homelab-iac/profile_infra.yaml`) — infrastructure profile overlay that augments expected services from Ansible-defined units.

The `_merged_meta()` helper deep-merges `node_metadata.json` with `profile_infra.yaml`, extracting defined service units and appending them to each node's `expected_services` list.

## Deployment & Wiring

### Ports & Services

| Hostname | Service | Port |
|:---------|:--------|:-----|
| `infra-pi-01` (`192.168.1.110`) | telemetry-server | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `:3000` |
| `caddy-proxy` (`192.168.1.2`) | Caddy reverse proxy | `:443` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

### Integration Points

- **Raphael workflows** emit events via `POST /api/events` for AI time-window labeling and Grafana annotation overlays.
- **`homelab-iac` Ansible callback plugin** records deployment and state-change events into `node_events`, enabling correlation between infrastructure changes and metric anomalies.
- **`lab-runner`** consumes the collector API (`/api/series`, `/api/nodes`) and the `build_topology_json()` payload for health scoring (`score_metric`, `compute_node_health`) and live utilization probing (`collect_live_util`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, preventing lock contention between the collector and Grafana. |
| **DMI** | Desktop Management Interface — a standard for reporting hardware information (manufacturer, serial, BIOS) exposed by the motherboard firmware. |
| **UAS** | USB Attached SCSI — a protocol that enables command queuing over USB but can cause instability on certain bridge chips; disabled here via kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3.x host controller standard; VL805 is a common chip that can reset under heavy I/O without quirks. |
| **PXE** | Preboot Execution Environment — a network boot protocol used by diskless nodes to load their OS image over the LAN. |
| **LBU** | Alpine Linux's `lbu` (lbu = "Local Backup Utility") manages the diskless overlay, persisting config changes into the boot archive. |
| **VRAM** | Video RAM — dedicated memory on a GPU; tracked here to monitor AI workload memory pressure. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput used to detect disk bottlenecks. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from initial letters (e.g., CPU, RAM, GPU). |
| **Hub-and-spoke** | A network topology where all agents (spokes) report to a central server (hub), simplifying collection and reducing mesh complexity. |
| **Rolling average**

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:49 PM EST.*
