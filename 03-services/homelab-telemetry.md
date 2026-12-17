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

| Table | Contents |
|:------|:---------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling. |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + latest inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series metric rows |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change annotation |

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The `telemetry_payload.py` script in `lab-runner` assembles topology-aware telemetry payloads. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, producing enriched node entries with `role_badge`, `purpose`, and `expected_services`. It reads thresholds from `telemetry_cfg/thresholds.json` and leverages `topology.py` for inventory data, `eval_thresholds.py` for health scoring, `hw_profile_loader.py` for hardware specs, and `live_util_probe.py` for live utilization collection.

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot image.

## Deployment & Wiring

### Ports

| Service | Port | Role |
|:--------|:-----|:-----|
| Telemetry Server | `8091` | Ingest & API on `infra-pi-01` |
| Grafana | `3000` | Dashboard (read-only SQLite) |
| Caddy | `443` | TLS reverse proxy → Grafana |

### Key Hosts

| Host | IP | Function |
|:-----|:---|:---------|
| `infra-pi-01` | `192.168.1.110` | Telemetry server + SQLite DB |
| Caddy proxy | `192.168.1.2` | TLS termination for Grafana |

### Persistence & Boot

On diskless Alpine Pis, the telemetry agent and its configuration live under `/opt/homelab-telemetry` and are baked into the PXE boot image via `lbu package`. The SQLite database resides on persistent storage at `/mnt/telemetry-data/telemetry.db`. The `node_inventory` table is refreshed on boot and on a 6-hour cycle to capture hardware changes.

### Integration Points

- **Raphael workflows** POST to `/api/events` to annotate Grafana dashboards with activity spans.
- **`homelab-iac` Ansible callback plugin** emits state-change events for deployment tracking.
- **`lab-runner`** uses the collector API (`/api/nodes/<node_id>`) for hardware spec refreshes and builds enriched topology payloads combining live telemetry with IaC-defined service expectations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes by staging changes in a separate file before committing. |
| **DMI** | Desktop Management Interface — standardized hardware identification data (manufacturer, serial, BIOS info) exposed by the motherboard. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here via quirk to avoid xHCI controller resets. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard; VL805 is a common chip with known stability issues under UAS. |
| **PXE** | Preboot Execution Environment — network booting protocol used to diskless-boot Alpine Pis without local storage. |
| **lbu** | Alpine's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless Alpine systems, saving config across reboots. |
| **VRAM** | Video RAM — dedicated memory on a GPU; monitored here for AI workload right-sizing decisions. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput used to characterize disk performance. |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication; terminated by Caddy at the reverse proxy. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, machine-readable configuration (e.g., Ansible playbooks, YAML profiles). |
| **Hub-and-spoke** | A

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:40 PM EST.*
