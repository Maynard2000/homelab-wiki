# homelab-telemetry

## Purpose & Architecture

The `homelab-telemetry` project is a lightweight, zero-dependency telemetry pipeline built for workload correlation and AI right-sizing across a mixed fleet of x86 Ubuntu nodes, NVIDIA Jetson boards, and diskless Alpine Raspberry Pis. It collects hardware metrics, stores them in a SQLite WAL-mode database, and surfaces them through Grafana dashboards accessible at `https://maynard-homelab.dev`.

### Architecture Overview

The system follows a three-tier hub-and-spoke model:

1. **Telemetry Agents** run on every cluster node as a Python [stdlib-only](/glossary#stdlib-only) service. They sample system metrics at 2-second intervals and emit 30-second rolling averages via HTTP POST to the central collector.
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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals, then emits a 30-second rolling average to the collector's `/api/ingest` endpoint.

### Telemetry Server & Collector API

The server on `infra-pi-01` listens on port `8091` and exposes the following endpoints:

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + inventory |
| `GET` | `/api/nodes/<node_id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series metric rows |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change annotation |

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

Three tables form the data model:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Lightweight activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Payload Builder (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` assembles topology and telemetry payloads for the dashboard. It merges data from multiple sources:

- **`INV_JSON`** — Node inventory from topology collection.
- **`thresholds.json`** (`telemetry_cfg/thresholds.json`) — Alert thresholds for metric scoring.
- **`node_metadata.json`** (`telemetry_cfg/node_metadata.json`) — Per-node role badges, purpose, and expected services.
- **`profile_infra.yaml`** (`~/homelab-iac/profile_infra.yaml`) — Infrastructure profile defining node services; merged into metadata so `expected_services` stays in sync with Ansible-defined units.

The function `build_topology_json(live=True)` collects live telemetry via `collect_telemetry()`, scores metrics against thresholds, computes node health, and returns a unified JSON payload for the UI.

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | `8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `3000` | Grafana dashboards |
| Caddy (`192.168.1.2`) | `443` | Reverse proxy → Grafana |

### Data Flow

1. Agents on all cluster nodes POST to `http://192.168.1.110:8091/api/ingest` every 30 seconds.
2. Hardware inventory is upserted via `POST /api/inventory` on boot and every 6 hours.
3. Raphael and Ansible workflows emit annotations via `POST /api/events`.
4. Grafana reads `telemetry.db` directly (read-only) using the `frser-sqlite-datasource` plugin.
5. Caddy at `192.168.1.2` terminates TLS for `https://maynard-homelab.dev` and proxies to Grafana on `:3000`.

### Persistence & Recovery

On diskless Alpine nodes, the telemetry agent and its configuration live in the Alpine `lbu` overlay. After any change, run `lbu commit` to bake updates into the PXE-booted root filesystem image stored at `/opt/infra/pxe/`. This ensures the telemetry agent is always present after a node reboot without manual intervention.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads while a write is in progress. |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here to avoid xHCI resets. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard. |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless node provisioning. |
| **lbu** | Alpine's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless Alpine systems. |
| **stdlib-only** | Python code using only the standard library; no third-party pip packages required. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:07 AM EST.*
