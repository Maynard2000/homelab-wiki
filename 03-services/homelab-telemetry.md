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
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds) |
| `node_metrics` | 30s rolling averages (`cpu_pct`, `ram_pct`, `gpu_pct`, `temp_c`, etc.) |
| `node_events` | Activity/state-change markers for Grafana annotations |

`node_inventory` is upserted on boot and every 6 hours. `node_metrics` captures `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, and `top_mem_proc`. `node_events` records `ts`, `end_ts`, `event_type`, `label`, and `meta_json` spans emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin.

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series across nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity annotation span |

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The `telemetry_payload.py` script in `lab-runner` orchestrates topology-aware telemetry. It imports from `topology` (for `INV_JSON` and `collect_telemetry`), `eval_thresholds` (for scoring and node health), `hw_profile_loader`, and `live_util_probe`. Configuration is sourced from:

- `telemetry_cfg/thresholds.json` — alert thresholds
- `telemetry_cfg/node_metadata.json` — per-node role badges, purpose, expected services
- `~/homelab-iac/profile_infra.yaml` — infrastructure profile merged at runtime

The `_merged_meta()` function combines static `node_metadata.json` with live service definitions from `profile_infra.yaml`, ensuring expected-services lists stay current with declared Ansible units. The `build_topology_json(live)` function reads the inventory JSON, applies thresholds, and optionally collects live utilization probes.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|:--------|:-----|:-----|
| Telemetry Server | `8091` | `infra-pi-01` |
| Grafana | `3000` | `infra-pi-01` |
| Caddy Reverse Proxy | `443` | `192.168.1.2` |

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`):** The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence:** Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

### Data Flow Summary

1. Agents POST 30-second averaged metrics to `infra-pi-01:8091/api/ingest`.
2. Raphael and Ansible callbacks POST event annotations to `/api/events`.
3. Hardware inventory is upserted via `/api/inventory` on boot and every 6 hours.
4. Grafana queries the SQLite database read-only via `frser-sqlite-datasource`.
5. Caddy at `192.168.1.2` terminates TLS and proxies `https://maynard-homelab.dev` to Grafana.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by firmware |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here to avoid resets |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless nodes |
| **LBU** | Alpine's `lbu` (lbu = local backup utility) — manages persistent overlay on diskless Alpine |
| **TLA** | Three-Line Acronym — any abbreviation of three or more capitalised letters |
| **VRAM** | Video RAM — memory dedicated to GPU framebuffers and compute workloads |
| **IOPS** | Input/Output Operations Per Second — a storage throughput metric |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication |
| **Hub-and-spoke** | A topology where all agents (spokes) report to a central server (hub) |
| **Rolling average** | A statistical mean computed over a sliding time window (here, 30 seconds) |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:08 PM EST.*
