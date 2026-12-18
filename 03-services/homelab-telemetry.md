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

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:------|:---------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds) |
| `node_metrics` | 30s rolling averages (`cpu_pct`, `ram_pct`, `gpu_pct`, `temp_c`, etc.) |
| `node_events` | Activity/state-change markers for Grafana annotations |

The `node_inventory` table is upserted on boot and every 6 hours. The `node_metrics` table captures `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, and `top_mem_proc`. The `node_events` table records `ts`, `end_ts`, `event_type`, `label`, and `meta_json` emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin.

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/series?mins=60` | Query recent metric rows |
| `POST` | `/api/inventory` | Upsert hardware inventory |
| `POST` | `/api/ingest` | Insert 30s metric sample |
| `POST` | `/api/events` | Record activity annotation |

### Telemetry Payload Builder (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` assembles topology and health data. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `~/homelab-iac/profile_infra.yaml`, scoring metrics against thresholds in `telemetry_cfg/thresholds.json`. It uses `topology.py` for inventory, `eval_thresholds.py` for health scoring, `hw_profile_loader.py` for hardware specs, and `live_util_probe.py` for live utilization collection.

## Deployment & Wiring

### Ports & Services

| Host | Service | Port |
|:-----|:--------|:-----|
| `infra-pi-01` (`192.168.1.110`) | telemetry-server | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `:3000` |
| Caddy proxy (`192.168.1.2`) | HTTPS reverse proxy | `:443` |

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry state survives diskless reboots.

### Data Flow Summary

1. Agents POST to `POST /api/ingest` every 30 seconds with averaged metrics.
2. Raphael and Ansible emit annotations via `POST /api/events`.
3. Grafana queries `telemetry.db` read-only through the `frser-sqlite-datasource` plugin.
4. Caddy terminates TLS at `maynard-homelab.dev` and proxies to Grafana on `:3000`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — firmware data source for hardware identification |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain bridge chips |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless nodes |
| **LBU** | Alpine Linux's `lbu` (lbu commit/package) — manages persistent overlay on diskless installs |
| **VRAM** | Video RAM — dedicated memory on a GPU |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric |
| **TLS** | Transport Layer Security — encryption protocol terminated by Caddy |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like CPU, RAM, NIC |
| **Hub-and-spoke** | Architecture where all nodes report to a central collector (hub) |
| **Rolling average** | Metric computed over a sliding time window (here, 30 seconds) |
| **Stdlib-only** | Python code using only the standard library — no external pip packages |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:11 AM EST.*
