# homelab-telemetry

## Purpose & Architecture

The `homelab-telemetry` project is a lightweight, zero-dependency telemetry pipeline built for workload correlation and AI right-sizing across a mixed fleet of x86 Ubuntu nodes, NVIDIA Jetson boards, and diskless Alpine Raspberry Pis. It collects hardware metrics, stores them in a SQLite WAL-mode database, and surfaces them through Grafana dashboards accessible at `https://maynard-homelab.dev`.

### Architecture Overview

The system follows a three-tier hub-and-spoke model:

1. **[Telemetry](/glossary#telemetry) Agents** run on every cluster node as a Python stdlib-only service. They sample system metrics at 2-second intervals and emit 30-second rolling averages via HTTP POST to the central collector.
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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and rolled up into 30-second averages before being POSTed to the collector at `:8091`.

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

### Payload Builder (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` orchestrates topology-aware telemetry assembly. It imports from:

- `topology` — reads `INV_JSON` and calls `collect_telemetry()`
- `eval_thresholds` — loads thresholds from `telemetry_cfg/thresholds.json`, scores metrics, and computes node health
- `hw_profile_loader` — loads hardware spec profiles via `load_hw_specs()`
- `live_util_probe` — collects live utilization via `collect_live_util()`

Node metadata is merged from two sources: a static `telemetry_cfg/node_metadata.json` and the dynamic `homelab-iac/profile_infra.yaml`. The merge function `_merged_meta()` enriches each node entry with `role_badge` (defaulting to `WORKER`), `purpose`, and `expected_services` derived from the infra YAML's defined service units.

The `build_topology_json(live=False)` function assembles the full topology payload by reading the inventory JSON, applying thresholds, merging metadata, and optionally collecting live telemetry.

## Deployment & Wiring

### Ports & Endpoints

| Host | Port | Service |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboard |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → `maynard-homelab.dev` |

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`):** The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence:** Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive at `/opt/infra/pxe/`. This ensures telemetry agent code survives diskless reboots without a persistent root filesystem.

### Data Flow Summary

1. Agents POST 30-second averaged metrics to `POST /api/ingest` on `infra-pi-01:8091`.
2. Raphael and Ansible workflows emit annotations via `POST /api/events`.
3. Hardware inventory is upserted via `POST /api/inventory` on boot and every 6 hours.
4. Grafana reads `telemetry.db` directly (read-only) through the `frser-sqlite-datasource` plugin.
5. Caddy terminates TLS at `192.168.1.2` and proxies to Grafana on `:3000`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without locking the entire database. |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI (manufacturer, serial, RAM slot info). |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here via quirk to avoid xHCI resets under sustained I/O. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard; the VL805 chip on Pis implements this. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless Alpine nodes to load their root filesystem over the network. |
| **LBU** | Alpine Linux's `lbu` (lbu = "Local Backup Utility") — manages the persistent overlay on diskless/alpine systems. |
| **VRAM** | Video RAM — dedicated memory on a GPU; tracked here for AI workload right-sizing decisions. |
| **TLA** | Three-Letter Acronym — the shorthand abbreviations defined

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:57 PM EST.*
