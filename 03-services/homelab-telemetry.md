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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second rolling windows before being POSTed to the collector at `/api/ingest`.

### Telemetry Server & Collector API

The server on `infra-pi-01` listens on port `8091` and exposes a REST API:

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series across nodes |
| `POST` | `/api/inventory` | Upsert static hardware specs |
| `POST` | `/api/ingest` | Insert 30s averaged metric |
| `POST` | `/api/events` | Record activity annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses three tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Payload Assembly (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` orchestrates topology-aware payload construction. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, pulling expected services per host. It loads hardware profiles via `hw_profile_loader`, applies scoring thresholds from `telemetry_cfg/thresholds.json`, and can optionally collect live utilization probes via `live_util_probe`.

## Deployment & Wiring

### Ports & Services

| Host | Service | Port |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | telemetry-server | `8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `3000` |
| `caddy-proxy` (`192.168.1.2`) | Caddy reverse proxy | `443` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

### Integration Points

- **Raphael workflows** POST to `/api/events` to annotate deployment windows and state changes.
- **Ansible callback plugin** (`homelab-iac`) emits event annotations automatically during playbook runs.
- **Grafana** reads SQLite directly (no intermediate API layer) using the `frser-sqlite-datasource` plugin for low-latency dashboard queries.
- **Caddy** at `192.168.1.2` terminates TLS for `https://maynard-homelab.dev` and proxies to Grafana on `:3000`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — standardized hardware identification data |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain bridge chips |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless nodes |
| **LBU** | Alpine's `lbu` (lbu = local backup utility) — manages diskless overlay persistence |
| **VRAM** | Video RAM — dedicated memory on a GPU |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS |
| **REST** | Representational State Transfer — architectural style for HTTP APIs |
| **Hub-and-spoke** | Topology where all nodes report to a central collector |
| **Rolling average** | A metric computed over a sliding time window (here, 30 seconds) |
| **Stdlib-only** | Using only Python's standard library — no external pip packages required |
| **Raphael** | The AI assistant that orchestrates homelab workflows and emits telemetry events |
| **Ansible callback plugin** | A plugin that hooks into Ansible's event system to emit annotations |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:37 PM EST.*
