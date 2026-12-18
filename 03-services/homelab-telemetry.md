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

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses three core tables:

| Table | Purpose |
|:------|:--------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, NIC speeds) |
| `node_metrics` | 30s rolling averages (`cpu_pct`, `ram_pct`, `gpu_pct`, `temp_c`, etc.) |
| `node_events` | Activity/state-change markers for Grafana annotations |

`node_inventory` is upserted on boot and every 6 hours. `node_metrics` captures `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, and `top_mem_proc`. `node_events` records `ts`, `end_ts`, `event_type`, `label`, and `meta_json` spans emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin.

### Collector API (`:8091`)

| Method | Path | Purpose |
|:------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | All enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series across nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity annotation span |

### Payload Assembly (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` orchestrates topology-aware payload construction. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, producing enriched topology JSON. Key helpers include `collect_telemetry()` for live probes, `score_metric()` and `compute_node_health()` from `eval_thresholds`, and `load_hw_specs()` from `hw_profile_loader`. Thresholds are defined in `telemetry_cfg/thresholds.json`.

## Deployment & Wiring

### Ports & Services

| Host | Service | Port |
|:-----|:--------|:-----|
| `infra-pi-01` (`192.168.1.110`) | telemetry-server | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `:3000` |
| Caddy proxy (`192.168.1.2`) | Reverse proxy | `:443` |

### Diskless Alpine Persistence

On `infra-pi-01`, configuration and `/opt/homelab-telemetry` are persisted via Alpine's `lbu` (Local Backup) mechanism:

```bash
lbu include /opt/homelab-telemetry && lbu package
```

This commits the overlay into the netboot artifact at `/opt/infra/pxe/`, ensuring telemetry state survives diskless reboots.

### USB mSATA Bridge Quirk

The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter on `infra-pi-01` requires a kernel quirk to disable UAS streams and prevent VL805 xHCI resets under write load. Add to `/opt/infra/pxe/cmdline.txt`:

```
usb-storage.quirks=174c:55aa:u
```

### Integration Points

- **Raphael workflows** POST to `/api/events` for annotation spans and query `/api/nodes/<id>` during `REFRESH SPECS` operations.
- **Ansible callback plugin** (`homelab-iac`) emits `node_events` rows for deployment lifecycle tracking.
- **Grafana** reads SQLite directly (no intermediate API layer) via the `frser-sqlite-datasource` plugin for dashboard rendering.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — standardized hardware identification data from firmware |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here for stability |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard |
| **LBU** | Local Backup — Alpine Linux's overlay persistence tool for diskless setups |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless node provisioning |
| **VRAM** | Video RAM — memory dedicated to GPU framebuffers and compute workloads |
| **IOPS** | Input/Output Operations Per Second — a storage performance metric |
| **NIC** | Network Interface Controller — physical or virtual network hardware |
| **TLA** | Three-Letter Acronym — shorthand abbreviations used throughout infrastructure docs |
| **stdlib** | Python Standard Library — built-in modules requiring no external package installation |
| **Caddy** | A web server acting as reverse proxy, handling TLS termination for `maynard-homelab.dev` |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:55 AM EST.*
