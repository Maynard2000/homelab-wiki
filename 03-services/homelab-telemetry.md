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
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds) |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `ram_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc` |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) for Grafana annotations and AI time-window labeling |

Inventory is upserted on boot and every 6 hours. Events are emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin.

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | All enrolled nodes + latest inventory JSON |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change annotation |

### Telemetry Payload & Topology Integration

The `lab-runner/telemetry_payload.py` module enriches topology data by merging node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`. It builds a unified topology JSON combining inventory, threshold scoring (`telemetry_cfg/thresholds.json`), hardware profiles, and live utilization probes. Each node entry carries a `role_badge`, `purpose`, and `expected_services` list derived from the IaC profile.

### Grafana Dashboard

The command-center dashboard (`homelab-command-center.json`) reads from SQLite via the `frser-sqlite-datasource` plugin and visualizes fleet-wide metrics, per-node drill-downs, and event annotations.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|:-----|:-----|:--------|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana (read-only SQLite) |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → `maynard-homelab.dev` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

### Data Flow

1. Agent samples at 2s → computes 30s rolling average → `POST /api/ingest`
2. Collector writes to `node_metrics` in SQLite WAL mode
3. Grafana queries SQLite directly for dashboard panels
4. Raphael and Ansible callbacks emit events via `POST /api/events` for annotation overlays

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — hardware identification data exposed by the BIOS/UEFI |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here for stability |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless nodes |
| **LBU** | Alpine Linux's `lbu` (lbu = "local backup utility") — manages diskless overlay persistence |
| **VRAM** | Video RAM — memory allocated on the GPU for framebuffers and compute workloads |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput |
| **NIC** | Network Interface Controller — physical or virtual network hardware |
| **RAG** | Retrieval-Augmented Generation — pattern combining live data retrieval with LLM generation |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configs |
| **SQLite** | A self-contained, serverless SQL database engine stored as a single file |
| **Caddy** | A web server acting as reverse proxy, providing TLS termination and routing |
| **Grafana** | An open-source dashboard platform for visualizing time-series data |
| **Rolling Average** | A statistical mean computed over a sliding time window (here, 30 seconds) |

---
*Curated by Raphael from Git + RAG on 2026-12-23 02:03 AM EST.*
