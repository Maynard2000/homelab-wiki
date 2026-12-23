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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals. Every 30 seconds it computes rolling averages and POSTs a JSON payload to the server's `/api/ingest` endpoint.

### Telemetry Server & Collector API

The server on `infra-pi-01` listens on port `8091` and exposes the following endpoints:

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series metric rows |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change span |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses WAL mode and contains three core tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages including `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, and `top_mem_proc`.
- **`node_events`** — Lightweight activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Grafana Dashboard

The primary dashboard (`homelab-command-center.json`) is provisioned in Grafana and reads from the SQLite database via the `frser-sqlite-datasource` plugin. It visualizes fleet-wide CPU, memory, GPU, thermal, and event annotation data.

### Telemetry Payload & Topology Integration

The `lab-runner` project integrates with telemetry via `telemetry_payload.py`, which merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`. It builds topology JSON using inventory data, threshold scoring (`telemetry_cfg/thresholds.json`), and live utilization probes for health computation.

## Deployment & Wiring

### Ports & Network

| Host | Port | Service |
|------|------|---------|
| `infra-pi-01` (`192.168.1.110`) | `8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `3000` | Grafana dashboard |
| Caddy (`192.168.1.2`) | `443` | Reverse proxy → Grafana |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

### Data Flow

1. Agents POST to `http://192.168.1.110:8091/api/ingest` every 30 seconds.
2. Agents POST inventory to `/api/inventory` on boot and every 6 hours.
3. Raphael and Ansible callbacks POST to `/api/events` for workflow annotations.
4. Grafana queries `telemetry.db` directly (read-only) for dashboard rendering.
5. Caddy proxies `https://maynard-homelab.dev` → `localhost:3000` on `infra-pi-01`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes without locking. |
| **DMI** | Desktop Management Interface — standardized hardware identification data (motherboard, BIOS, memory slots). |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here to avoid xHCI resets. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard. |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless Alpine nodes. |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages persistent overlay packages on diskless systems. |
| **VRAM** | Video RAM — dedicated memory on a GPU, tracked for AI workload right-sizing. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput. |
| **RAG** | Retrieval-Augmented Generation — pattern where live telemetry enriches AI context windows. |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like CPU, RAM, NIC used throughout. |
| **NIC** | Network Interface Controller — physical or virtual network adapter; link speed tracked in inventory. |
| **Hub-and-spoke** | Architecture where all agents (spokes) report to a central server (hub). |
| **Rolling average** | A metric computed over a sliding time window (here, 30s) to smooth spikes. |
| **Ansible callback plugin** | A plugin that hooks into Ansible's event loop to emit

---
*Curated by Raphael from Git + RAG on 2026-12-23 12:44 AM EST.*
