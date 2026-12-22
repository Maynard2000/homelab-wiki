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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are coalesced into 30-second rolling averages and POSTed to the collector at `/api/ingest`.

### Telemetry Server & Collector API

The server on `infra-pi-01` listens on port `8091` and exposes a REST-style API:

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series across nodes |
| `POST` | `/api/inventory` | Upsert static hardware specs |
| `POST` | `/api/ingest` | Insert 30s averaged metric |
| `POST` | `/api/events` | Record activity/state annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses WAL mode and contains three tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Lightweight activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Payload Builder (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` orchestrates topology-aware payload construction. It merges:

- **`telemetry_cfg/thresholds.json`** — Alert thresholds per metric.
- **`telemetry_cfg/node_metadata.json`** — Per-node role badges, purpose strings, and expected services.
- **`profile_infra.yaml`** (from `homelab-iac`) — Infrastructure node definitions with service lists, merged into metadata at runtime via `_merged_meta()`.

The `build_topology_json(live=True)` function collects live telemetry via `collect_telemetry()`, scores metrics against thresholds, computes node health, and enriches with hardware profiles from `hw_profile_loader`.

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot image, ensuring telemetry survives power cycles on diskless nodes.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|------|------|---------|
| `infra-pi-01` (`192.168.1.110`) | `8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `3000` | Grafana dashboards |
| Caddy (`192.168.1.2`) | `443` | Reverse proxy → Grafana |

### Data Flow

1. Agents POST to `http://192.168.1.110:8091/api/ingest` every 30 seconds.
2. Inventory upserts hit `/api/inventory` on boot and every 6-hour cycle.
3. Raphael and Ansible workflows emit annotations via `/api/events`.
4. Grafana reads `telemetry.db` directly (no intermediate API layer for dashboards).
5. Caddy terminates TLS at `192.168.1.2` and proxies to Grafana on `:3000`.

### Persistence & Recovery

On diskless Alpine Pis, the telemetry agent and its configuration live in the Alpine Local Backup (`lbu`) overlay. After any change, run `lbu package` to commit to the PXE-served boot image. The SQLite database resides on persistent USB mSATA storage at `/mnt/telemetry-data/`, immune to overlay resets.

### Integration Points

- **`homelab-iac` Ansible callback plugin** writes `node_events` for deployment annotations visible in Grafana.
- **`lab-runner` topology builder** consumes live telemetry for AI right-sizing decisions and node health scoring.
- **Raphael `REFRESH SPECS`** command queries `/api/nodes/<id>` to pull current hardware inventory for capacity planning.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **WAL** | Write-Ahead Logging — SQLite journaling mode allowing concurrent reads during writes |
| **GPU** | Graphics Processing Unit — parallel processor for graphics/AI workloads |
| **VRAM** | Video RAM — memory dedicated to GPU operations |
| **DMI** | Desktop Management Interface — standardized hardware identification data |
| **UAS** | USB Attached SCSI — protocol enabling command queuing over USB; disabled here for stability |
| **xHCI** | eXtensible Host Controller Interface — USB 3.x controller standard |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **lbu** | Alpine Local Backup — tool persisting changes to diskless Alpine overlays |
| **PXE** | Preboot eXecution Environment — network-based OS boot without local storage |
|

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:54 AM EST.*
