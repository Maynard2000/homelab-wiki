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

Each node runs a lightweight Python agent that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second windows before being POSTed to the collector at `:8091`.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:---|:---|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling. |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + latest hardware inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch hardware inventory for a single node |
| `GET` | `/api/series?mins=60` | Query recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory for a node |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity or state-change annotation span |

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The `build_topology_json()` function assembles a live or cached topology view by merging:

- **`INV_JSON`** — node inventory from the collector API.
- **`THRESH_JSON`** (`telemetry_cfg/thresholds.json`) — scoring thresholds for health evaluation.
- **`META_JSON`** (`telemetry_cfg/node_metadata.json`) — role badges, purpose strings, and expected services per node.
- **`profile_infra.yaml`** (`~/homelab-iac/profile_infra.yaml`) — infrastructure profile that augments metadata with defined services from Ansible node declarations.

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto the base metadata, ensuring expected-services lists stay in sync with the IaC source of truth.

## Deployment & Wiring

### Ports & Endpoints

| Host | Port | Service |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboards |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → `maynard-homelab.dev` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

### Data Flow Summary

1. Agents sample at 2s → average over 30s → `POST /api/ingest` to `infra-pi-01:8091`.
2. Collector writes to SQLite WAL-mode DB at `/mnt/telemetry-data/telemetry.db`.
3. Grafana reads the DB directly via `frser-sqlite-datasource`.
4. Caddy proxies `https://maynard-homelab.dev` → Grafana `:3000`.
5. Raphael and Ansible callbacks emit events via `POST /api/events` for annotation and AI correlation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without locking the entire database. |
| **DMI** | Desktop Management Interface — standardized hardware identification data (motherboard, BIOS, system info) exposed by firmware. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB for faster storage; disabled here via quirk to avoid resets. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard (Intel). |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless node provisioning. |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages the diskless overlay by packaging changes into the boot archive. |
| **IaC** | Infrastructure as Code — declarative configuration (e.g., Ansible, YAML) treated as the source of truth for system state. |
| **VRAM** | Video RAM — memory dedicated to GPU workloads; tracked here for AI right-sizing decisions. |
| **TLA** | Three-Letter Acronym — shorthand abbreviation like WAL, DMI, or PXE. |
| **Rolling Average** | A statistical mean computed over a sliding time window (here, 30 seconds) to smooth out instantaneous spikes. |
| **Hub-and-Spoke** | A topology where all agents (spokes) report to a central server (hub), simplifying collection and storage.

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:08 AM EST.*
