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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second rolling windows before being POSTed to the collector at `:8091`.

### Telemetry Server & Collector API

The server on `infra-pi-01` exposes a REST API on port `8091`:

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/nodes/<node_id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series metric rows |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` contains three tables:

| Table | Contents |
|:---|:---|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling. |

### Payload Assembly (`telemetry_payload.py`)

The `telemetry_payload.py` script in `lab-runner` orchestrates topology-aware telemetry payloads. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, producing a unified view of each node's role badge, purpose, and expected services. Key modules it pulls from:

- **`topology.py`** — reads `INV_JSON` and calls `collect_telemetry()` for live or cached data.
- **`eval_thresholds.py`** — loads `telemetry_cfg/thresholds.json`, scores metrics, and computes node health.
- **`hw_profile_loader.py`** — loads hardware spec profiles for right-sizing analysis.
- **`live_util_probe.py`** — collects live utilization via `collect_live_util()`.

The `_merged_meta()` function walks `profile_infra.yaml`, extracts defined services per node, and appends them to the `expected_services` list in the metadata JSON, ensuring Grafana dashboards and AI workflows have full service-awareness.

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives reboots on diskless nodes.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | `8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `3000` | Grafana dashboards |
| Caddy (`192.168.1.2`) | `443` | Reverse proxy → Grafana |

### Data Flow

1. Agents on all cluster nodes POST 30-second averaged metrics to `infra-pi-01:8091/api/ingest`.
2. Static inventory is upserted via `POST /api/inventory` on boot and every 6 hours.
3. Raphael and Ansible workflows emit annotations via `POST /api/events` for Grafana overlay markers.
4. Grafana reads `telemetry.db` directly (read-only) through the `frser-sqlite-datasource` plugin.
5. Caddy at `192.168.1.2` terminates TLS and proxies `https://maynard-homelab.dev` to Grafana on `:3000`.

### Configuration Files

| File | Role |
|:---|:---|
| `telemetry_cfg/thresholds.json` | Metric thresholds for health scoring |
| `telemetry_cfg/node_metadata.json` | Per-node role, purpose, expected services |
| `homelab-iac/profile_infra.yaml` | Infrastructure node/service definitions |
| `/opt/infra/pxe/cmdline.txt` | PXE kernel args (USB quirks) |

### Persistence on Diskless Nodes

Alpine diskless nodes use `lbu` (Alpine's local backup utility) to commit `/opt/homelab-telemetry` into the overlay archive. The archive is served via PXE/TFTP during netboot, ensuring the telemetry agent is always present after provisioning.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without locking the entire database. |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI (manufacturer, serial, RAM slot info). |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:14 PM EST.*
