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

### Telemetry Server & Collector API

The server on `infra-pi-01` listens on port `8091` and exposes a REST API under `/telemetry-api/*`:

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series metric rows |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses WAL mode and contains three tables:

| Table | Contents |
|:---|:---|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling. |

### Payload Construction (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` orchestrates topology-aware telemetry payloads. It merges node metadata from two sources:

- **`telemetry_cfg/node_metadata.json`** — base metadata (role badge, purpose, expected services).
- **`homelab-iac/profile_infra.yaml`** — infrastructure profile defining per-node services.

The `_merged_meta()` function overlays services defined in the infra YAML onto the base metadata, ensuring expected-service lists stay current without manual duplication. The `build_topology_json()` function assembles the full topology payload by reading the inventory JSON, loading thresholds from `telemetry_cfg/thresholds.json`, and optionally collecting live utilization probes via `live_util_probe.collect_live_util`.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|:---|:---|:---|
| Telemetry Server | `8091` | `infra-pi-01` (`192.168.1.110`) |
| Grafana | `3000` | `infra-pi-01` (`192.168.1.110`) |
| Caddy Reverse Proxy | `443` | `192.168.1.2` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot image, ensuring telemetry survives diskless reboots.

### Grafana Integration

Grafana reads directly from the SQLite database using the `frser-sqlite-datasource` plugin (no intermediate data source needed). Caddy at `192.168.1.2` reverse-proxies `https://maynard-homelab.dev` to Grafana on port `3000`, providing TLS termination and public access.

### Ansible & Raphael Integration

The `homelab-iac` Ansible callback plugin emits events to `POST /api/events`, enabling Grafana annotation overlays that correlate deployment activity with metric changes. Raphael workflows use `GET /api/nodes/<id>` for hardware spec refreshes (`REFRESH SPECS`) and `POST /api/events` for AI time-window labeling during workload correlation and right-sizing analysis.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without locking the entire database. |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI (manufacturer, serial, RAM slots). |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here via quirk to avoid xHCI resets under load. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3.x host controller standard. |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless Alpine nodes. |
| **LBU** | Alpine Linux's `lbu` (lbu = local backup utility) — manages the persistent overlay on diskless Alpine systems. |
| **TLA** | Three-Line Algorithm or Three-Letter Acronym — in this context, simply an abbreviation defined for clarity. |
| **VRAM** | Video RAM — memory dedicated to GPU workloads. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput. |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication (handled by Caddy). |
| **Raphael** | The AI assistant/workflow engine that consumes telemetry for workload correlation and right-sizing decisions. |
| **Rolling Average** | A statistical window that continuously updates by discarding

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:18 AM EST.*
