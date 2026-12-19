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

| Table | Purpose |
|:------|:--------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling. |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + latest hardware inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch hardware inventory for a single node |
| `GET` | `/api/series?mins=60` | Query recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory for a node |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity or state-change annotation span |

### Payload Assembly (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` orchestrates topology-aware payload construction. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `~/homelab-iac/profile_infra.yaml`, producing enriched topology JSON. Key inputs:

- `telemetry_cfg/thresholds.json` — scoring thresholds for health evaluation
- `telemetry_cfg/node_metadata.json` — role badges, purpose, expected services
- `profile_infra.yaml` — live service definitions merged into expected-services lists
- `topology.py` / `INV_JSON` — cluster inventory source
- `live_util_probe.py` — optional live utilization collection

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot artifact.

## Deployment & Wiring

### Ports

| Service | Port | Role |
|:--------|:-----|:-----|
| Telemetry Server | `8091` | Ingest API (POST) + query API (GET) |
| Grafana | `3000` | Dashboard read-only access |
| Caddy | `443` | TLS termination, reverse proxy to Grafana |

### Service Lifecycle

The telemetry server runs on `infra-pi-01` as a persistent service. Agents on cluster nodes POST every 30 seconds. The Ansible callback plugin in `homelab-iac` emits events to `/api/events` during playbook runs, enabling Grafana annotation overlays that correlate deployments with metric changes.

### Data Flow Summary

1. Agent samples at 2s → averages over 30s window → `POST /api/ingest`
2. On boot + every 6h → `POST /api/inventory` with DMI/device-tree specs
3. Raphael & Ansible → `POST /api/events` for annotation spans
4. Grafana queries SQLite directly via `frser-sqlite-datasource` plugin
5. Caddy proxies `https://maynard-homelab.dev` → Grafana `:3000`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — standardized hardware identification data |
| **UAS** | USB Attached SCSI — protocol enabling command queuing over USB; disabled here for stability |
| **xHCI** | eXtensible Host Controller Interface — USB 3.x host controller standard |
| **PXE** | Preboot Execution Environment — network boot protocol used for diskless nodes |
| **LBU** | Alpine Linux's `lbu` (lbu-commit/lbu-package) tool for persisting overlay changes |
| **VRAM** | Video RAM — memory on a GPU |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS |
| **RAG** | Retrieval-Augmented Generation — pattern combining retrieval with LLM generation |
| **TLA** | Three-Letter Acronym |
| **frser-sqlite-datasource** | Grafana plugin enabling direct SQLite queries without a traditional database server |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:51 PM EST.*
