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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals. Every 30 seconds it computes rolling averages and POSTs them to the collector at `:8091/api/ingest`.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:------|:---------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, NIC speeds) |
| `node_metrics` | 30s rolling averages (`cpu_pct`, `ram_pct`, `gpu_pct`, etc.) |
| `node_events` | Activity/state-change markers for Grafana annotations |

`node_inventory` is upserted on boot and every 6 hours. `node_metrics` captures `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, and `top_mem_proc`. `node_events` records `ts`, `end_ts`, `event_type`, `label`, and `meta_json` emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin.

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/series?mins=60` | Recent time-series rows |
| `POST` | `/api/inventory` | Upsert hardware inventory |
| `POST` | `/api/ingest` | Insert 30s metric sample |
| `POST` | `/api/events` | Record annotation span |

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The `telemetry_payload.py` script in `lab-runner` assembles topology and health data for Raphael. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, scoring metrics against thresholds in `telemetry_cfg/thresholds.json`. It pulls live utilization via `live_util_probe` and hardware specs via `hw_profile_loader`.

### Grafana Dashboards

Dashboards are stored in `homelab-telemetry/deploy/grafana/` and synced to the running Grafana instance via `sync-grafana.sh`. The primary dashboard (`homelab-command-center.json`) provides fleet-wide visibility.

## Deployment & Wiring

### Ports & Services

| Host | Service | Port |
|:-----|:--------|:-----|
| `infra-pi-01` (`192.168.1.110`) | telemetry-server | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `:3000` |
| `192.168.1.2` | Caddy reverse proxy | `:443` |

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot artifact, ensuring telemetry survives diskless reboots.

### Grafana Sync

Dashboard JSON files in `homelab-telemetry/deploy/grafana/` are pushed to the live Grafana instance using `sync-grafana.sh`, which provisions dashboards via the Grafana HTTP API. The `frser-sqlite-datasource` plugin must be installed for Grafana to query `telemetry.db` directly.

### Integration Points

- **Raphael** queries `/api/nodes/<node_id>` for hardware specs during `REFRESH SPECS` workflows.
- **Ansible callback plugin** (`homelab-iac`) emits events to `/api/events` for deployment annotations.
- **`lab-runner`** uses `telemetry_payload.py` to build topology JSON combining inventory, live probes, and threshold scoring for AI-driven right-sizing decisions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — SQLite journaling mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — firmware table exposing hardware identity (serial, board, BIOS) |
| **UAS** | USB Attached SCSI — protocol enabling command queuing over USB; disabled here to avoid resets |
| **xHCI** | eXtensible Host Controller Interface — modern USB 3+ host controller standard |
| **PXE** | Preboot Execution Environment — network boot protocol used for diskless nodes |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages persistent overlay on diskless systems |
| **VRAM** | Video RAM — dedicated memory on a GPU |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric |
| **NIC** | Network Interface Controller — physical or virtual network adapter |
| **Caddy** | Web server acting as reverse proxy and TLS terminator |
| **Raphael** | The AI orchestration layer that consumes telemetry for right-sizing decisions |
| **Rolling Average** | Metric computed over a sliding time window (here, 30 seconds) to smooth spikes |

---
*Curated by Raphael from Git + RAG on 2026-12-23 01:30 AM EST.*
