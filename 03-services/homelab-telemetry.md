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

Each node runs a lightweight Python agent that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second windows before being POSTed to the collector. The agent uses only Python standard library modules—no pip dependencies—making it suitable for diskless Alpine nodes and minimal Ubuntu installs.

### Telemetry Payload Builder

The `telemetry_payload.py` module in `lab-runner` orchestrates topology-aware telemetry. It merges data from multiple sources:

| Source | Path | Purpose |
|:---|:---|:---|
| Node inventory | `INV_JSON` | Static hardware specs |
| Thresholds | `telemetry_cfg/thresholds.json` | Alert scoring bounds |
| Node metadata | `telemetry_cfg/node_metadata.json` | Roles, purposes |
| Infra profile | `~/homelab-iac/profile_infra.yaml` | Expected services |

The `_merged_meta()` function combines static `node_metadata.json` with live service definitions from `profile_infra.yaml`, auto-populating `expected_services` per node so that Grafana annotations and health scoring reflect actual declared workloads.

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses three tables:

- **`node_inventory`**: Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours.
- **`node_metrics`**: 30-second rolling averages including `cpu_pct`, `ram_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `gpu_watts`, `temp_c`, `throttled`, and top process names.
- **`node_events`**: Activity/state-change annotations with `ts`, `end_ts`, `event_type`, `label`, and `meta_json` for Grafana timeline overlays and AI time-window labeling.

### Collector API Endpoints

The telemetry server exposes a REST API on port `8091`:

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | All enrolled nodes + inventory |
| `GET` | `/api/series?mins=60` | Recent time-series metrics |
| `POST` | `/api/inventory` | Upsert hardware inventory |
| `POST` | `/api/ingest` | Insert metric sample |
| `POST` | `/api/events` | Record annotation span |

## Deployment & Wiring

### Ports & Network

| Host | Service | Port |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | telemetry-server | `8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `3000` |
| Caddy proxy (`192.168.1.2`) | HTTPS reverse proxy | `443` |

### Hardware Notes

The `infra-pi-01` node uses a diskless Alpine boot with a USB mSATA bridge (ASMedia ASMT1051, `174c:55aa`). This adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load. Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive.

### Integration with homelab-iac

The Ansible callback plugin in `homelab-iac` emits `node_events` entries to the collector API, enabling automated annotation of deployments, service restarts, and configuration changes directly on Grafana dashboards. Raphael workflows also POST events for AI-driven workload analysis windows.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — standardized hardware identification data |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain bridge chips |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless nodes |
| **LBU** | Local Backup Utility — Alpine Linux tool for persisting local changes in diskless setups |
| **VRAM** | Video RAM — memory dedicated to GPU workloads |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric |
| **TLS** | Transport Layer Security — encryption protocol used by Caddy for HTTPS |
| **REST** | Representational State Transfer — architectural style for the collector API |

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:20 PM EST.*
