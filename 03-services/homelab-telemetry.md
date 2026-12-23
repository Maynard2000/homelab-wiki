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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals. Every 30 seconds it computes rolling averages and POSTs them to the collector at `/api/ingest`.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:------|:---------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, NIC speeds); upserted on boot + every 6h |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `ram_pct`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `throttled`, `top_cpu_proc`, etc. |
| `node_events` | Activity/state-change markers (`event_type`, `label`, `meta_json`) for Grafana annotations and AI time-window labeling |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | All enrolled nodes + latest inventory JSON |
| `GET` | `/api/series?mins=60` | Recent time-series rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change annotation |

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The `lab-runner` module assembles topology-aware telemetry payloads. It merges data from multiple sources:

- **`INV_JSON`** — node inventory from topology collection
- **`thresholds.json`** (`telemetry_cfg/`) — scoring thresholds for metric evaluation
- **`node_metadata.json`** (`telemetry_cfg/`) — role badges, purpose, expected services
- **`profile_infra.yaml`** (`~/homelab-iac/`) — infrastructure profile defining services per node

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto node metadata, ensuring expected services stay in sync with Ansible-defined state. The `build_topology_json()` function produces a full topology snapshot, optionally including live telemetry via `collect_telemetry()`.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|:-----|:-----|:--------|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboard |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → `maynard-homelab.dev` |

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`):** The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence:** Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry state survives diskless reboots.

### Data Flow Summary

1. Agents sample at 2s → compute 30s rolling averages → `POST /api/ingest`
2. Raphael workflows and the `homelab-iac` Ansible callback plugin emit `POST /api/events` for annotations
3. Grafana reads `telemetry.db` directly (read-only) via the `frser-sqlite-datasource` plugin
4. Caddy terminates TLS at `maynard-homelab.dev` and proxies to Grafana on `:3000`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads while a write is in progress |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here to avoid xHCI resets |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless Alpine nodes |
| **LBU** | Alpine's `lbu` (lbu-overlay) tool for committing changes to the diskless overlay and packaging them for netboot |
| **VRAM** | Video RAM — dedicated memory on a GPU |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication (HTTPS) |
| **TLA** | Three-Letter Acronym — shorthand abbreviation like WAL, PXE, or DMI |
| **Hub-and-spoke** | Architecture where all nodes (spokes) report to a central server (hub) |
| **Rolling average** | A statistical mean computed over a sliding time window (here, 30 seconds) |
| **Ansible callback plugin** | A plugin that hooks into Ansible's execution lifecycle to emit events or metrics automatically |
| **frser-sqlite-datasource** | A Grafana plugin enabling direct SQL queries against SQLite databases without an intermediary API |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:09 PM EST.*
