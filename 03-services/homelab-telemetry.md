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

Each node runs a lightweight Python agent that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second windows before being POSTed to the collector at `:8091/api/ingest`.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:--|:--|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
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

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The `telemetry_payload.py` module in `lab-runner` assembles topology and health data for Raphael. It merges node metadata from two sources:

- **`telemetry_cfg/node_metadata.json`** — static per-node metadata (role badge, purpose, expected services).
- **`homelab-iac/profile_infra.yaml`** — live Ansible-defined services per node, merged at runtime via `_merged_meta()`.

Key functions:

- `build_topology_json(live=False)` — reads the inventory JSON, loads thresholds from `telemetry_cfg/thresholds.json`, merges metadata, and optionally calls `collect_telemetry()` for live data.
- `score_metric` / `compute_node_health` (from `eval_thresholds`) — evaluate collected metrics against configurable thresholds.
- `collect_live_util` (from `live_util_probe`) — probes live utilization on demand.
- `load_hw_specs` (from `hw_profile_loader`) — loads hardware profile specifications for right-sizing analysis.

### Hardware & Netboot Operational Notes

**USB mSATA Bridge Quirk (`infra-pi-01`):** The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence:** Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot image, ensuring telemetry survives diskless reboots.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|:--|:--|:--|
| Telemetry Server (collector API) | `8091` | HTTP |
| Grafana | `3000` | HTTP (behind Caddy) |
| Caddy Reverse Proxy | `443` | HTTPS |

### Data Flow

1. Agents on each cluster node POST 30-second averaged metrics to `infra-pi-01:8091/api/ingest`.
2. Raphael and Ansible workflows POST event annotations to `:8091/api/events`.
3. Grafana reads `telemetry.db` directly via the `frser-sqlite-datasource` plugin (read-only).
4. Caddy at `192.168.1.2` terminates TLS and proxies `https://maynard-homelab.dev` to Grafana on `:3000`.

### Key File Paths

| Path | Role |
|:--|:--|
| `/mnt/telemetry-data/telemetry.db` | SQLite WAL-mode database |
| `/opt/homelab-telemetry` | Telemetry agent/server code on diskless nodes |
| `telemetry_cfg/thresholds.json` | Metric evaluation thresholds |
| `telemetry_cfg/node_metadata.json` | Per-node role/purpose metadata |
| `~/homelab-iac/profile_infra.yaml` | Ansible-defined node services |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:--|:--|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without locking the entire database. |
| **DMI** | Desktop Management Interface — standardized hardware identification data (manufacturer, model, serial) exposed by the BIOS/UEFI. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB for faster storage; disabled here via quirk to avoid xHCI resets. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless Alpine Pis to load their OS image. |
| **LBU** | Alpine Linux's `lbu` (lbu = local backup utility) — manages the persistent overlay on diskless Alpine systems. |
| **VRAM** | Video RAM — dedicated memory on a GPU, tracked here for AI workload right-sizing. |
| **TLS** | Transport Layer Security — cryptographic protocol providing HTTPS encryption, terminated at Caddy. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:19 PM EST.*
