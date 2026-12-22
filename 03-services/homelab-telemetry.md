# homelab-telemetry

## Purpose & Architecture

The `homelab-telemetry` project is a lightweight, zero-dependency telemetry pipeline built for workload correlation and AI right-sizing across a mixed fleet of x86 Ubuntu nodes, NVIDIA Jetson boards, and diskless Alpine Raspberry Pis. It collects hardware metrics, stores them in a SQLite WAL-mode database, and surfaces them through Grafana dashboards accessible at `https://maynard-homelab.dev`.

### Architecture Overview

The system follows a three-tier hub-and-spoke model:

1. **[Telemetry](/glossary#telemetry) Agents** run on every cluster node as a Python [stdlib-only](/glossary#stdlib-only) service. They sample system metrics at 2-second intervals and emit 30-second rolling averages via HTTP POST to the central collector.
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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, [GPU](/glossary#gpu) utilization, [VRAM](/glossary#vram), power draw, and temperature. Samples are coalesced into 30-second rolling averages before being POSTed to the collector.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:------|:---------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, NIC speeds); upserted on boot + every 6h |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `ram_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc` |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) for Grafana annotations and AI time-window labeling |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + latest inventory |
| `GET` | `/api/nodes/<id>` | Fetch hardware inventory for one node |
| `GET` | `/api/series?mins=60` | Query recent time-series rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert a 30s averaged metric sample |
| `POST` | `/api/events` | Record an activity/state-change annotation |

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The `telemetry_payload.py` script in the `lab-runner` project orchestrates topology-aware telemetry collection. It merges data from multiple sources:

- **`INV_JSON`** — node inventory from the topology module.
- **`thresholds.json`** (`telemetry_cfg/thresholds.json`) — scoring thresholds for metric evaluation.
- **`node_metadata.json`** (`telemetry_cfg/node_metadata.json`) — per-node role badges, purpose descriptions, and expected services.
- **`profile_infra.yaml`** (`~/homelab-iac/profile_infra.yaml`) — infrastructure profile defining node services; merged into metadata at runtime via `_merged_meta()`.

The `build_topology_json(live=False)` function assembles a full topology snapshot: it loads the inventory, applies thresholds, merges metadata with infra-defined services, and optionally calls `collect_live_util` for real-time utilization probes.

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot artifact.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|:--------|:-----|:---------|
| Telemetry Server | `8091` | HTTP (internal) |
| Grafana | `3000` | HTTP (proxied) |
| Caddy Reverse Proxy | `443` | HTTPS (external) |

### Service Bring-Up

Services are brought online following the `homelab-iac` runbook (`service-bringup-sop.md`). The telemetry server runs as a systemd unit on `infra-pi-01`. The agent on each node POSTs to `http://192.168.1.110:8091/api/ingest` every 30 seconds.

### Grafana Access

Grafana reads directly from the SQLite WAL database using the `frser-sqlite-datasource` plugin. Caddy at `192.168.1.2` reverse-proxies `https://maynard-homelab.dev` to Grafana on port `3000`.

### Ansible Integration

The `homelab-iac` Ansible callback plugin emits events to `/api/events`, enabling Grafana annotation overlays and AI-driven time-window labeling for deployment correlation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads during writes by logging changes to a separate file before committing them to the main database. |
| **DMI** | Desktop Management Interface — a standard for reporting hardware information (motherboard, BIOS, memory slots) exposed by the system firmware. |
| **UAS** | USB Attached SCSI — a protocol that enables command queuing over USB for faster storage, but can cause instability with certain bridge chips. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard. |
| **PXE** | Preboot Execution Environment — a method of booting a machine over the network without a local disk. |
| **LBU** | Alpine Linux's `lbu` (lbu = "local backup utility") — manages the persistent overlay on diskless Alpine installations. |
| **VRAM** | Video RAM — dedicated memory on a GPU used for framebuffers, compute workloads, and model weights. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using exactly three letters (e.g., CPU, RAM). |
| **Hub-and-Spoke** | A network topology where all agents (spokes) communicate with a central server (hub), simplifying collection and management. |
| **Rolling Average** | A statistical technique where each data point is the mean of the last N samples, smoothing out spikes for trend analysis. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:32 AM EST.*
