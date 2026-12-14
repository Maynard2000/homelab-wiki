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

Each node runs a lightweight Python agent that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second windows before being POSTed to the collector at `:8091`.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:------|:---------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations. |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + latest hardware inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch inventory for a single node (Raphael `REFRESH SPECS`) |
| `GET` | `/api/series?mins=60` | Query recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory for a node |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity or state-change annotation span |

### Topology & Metadata Merging

The `telemetry_payload.py` module in `lab-runner` builds a topology JSON by merging three sources:

- **`INV_JSON`** — the Ansible inventory file listing cluster nodes.
- **`node_metadata.json`** (`telemetry_cfg/`) — per-node role badges, purpose strings, and expected services.
- **`profile_infra.yaml`** (`~/homelab-iac/`) — infrastructure profile defining services per node.

The `_merged_meta()` function overlays services defined in `profile_infra.yaml` onto the metadata entries, ensuring Grafana dashboards and Raphael health scoring always reflect the current declared state.

### Thresholds & Health Scoring

`telemetry_cfg/thresholds.json` defines alert thresholds consumed by `eval_thresholds.py`. The `score_metric` and `compute_node_health` functions evaluate live or cached telemetry against these thresholds to produce per-node health scores surfaced in the UI.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|:--------|:-----|:-----|
| Telemetry Server (collector API) | `8091` | `infra-pi-01` (`192.168.1.110`) |
| Grafana | `3000` | `infra-pi-01` (`192.168.1.110`) |
| Caddy Reverse Proxy | `443` | `192.168.1.2` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

### Grafana Datasource

Grafana reads directly from the SQLite database using the `frser-sqlite-datasource` plugin (no intermediate Prometheus or InfluxDB layer). Caddy at `192.168.1.2` reverse-proxies `https://maynard-homelab.dev` to Grafana on port `3000`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:-----|:-------------------------|
| **WAL** | Write-Ahead Logging — a SQLite journaling mode that allows concurrent reads while a write is in progress, preventing lock contention. |
| **DMI** | Desktop Management Interface — a standard for reporting hardware identity (manufacturer, serial, BIOS info) exposed by the motherboard. |
| **UAS** | USB Attached SCSI — a protocol enabling higher USB storage throughput; disabled here via quirk to avoid xHCI controller resets. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard. |
| **PXE** | Preboot Execution Environment — a method of booting a machine over the network without a local disk. |
| **LBU** | Alpine Linux's `lbu` (lbu = "Local Backup Utility") — manages the persistent overlay on diskless Alpine systems. |
| **VRAM** | Video RAM — memory dedicated to GPU workloads, tracked separately from system RAM. |
| **TLA** | Three-Letter Acronym — a shorthand term formed from the initial letters of a phrase (e.g., RAM, CPU). |
| **Hub-and-Spoke** | A network topology where all nodes (spokes) communicate through a central server (hub), simplifying collection and management. |
| **Rolling Average** | A statistical average computed over a sliding time window (here, 30 seconds), smoothing out momentary spikes. |
| **Caddy** | A web server commonly used as a reverse proxy with automatic HTTPS certificate management. |
| **frser-sqlite-datasource** | A Grafana plugin that allows SQLite databases to be queried directly as a dashboard data source. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:03 PM EST.*
