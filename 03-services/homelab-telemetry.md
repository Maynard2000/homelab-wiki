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

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses three core tables:

| Table | Contents |
|:---|:---|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `ram_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change markers (`event_type`, `label`, `meta_json`) emitted by Raphael workflows and the Ansible callback plugin for Grafana annotations. |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + hardware inventory |
| `GET` | `/api/series?mins=60` | Query recent time-series metrics |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert a 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change annotation |

### Payload Assembly (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` orchestrates topology-aware payload construction. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, scoring metrics against thresholds in `telemetry_cfg/thresholds.json`. The `build_topology_json()` function reads the Ansible inventory (`INV_JSON`), collects live telemetry via `collect_telemetry()`, and computes per-node health scores using `eval_thresholds.score_metric` and `compute_node_health`. Hardware specs are loaded from `hw_profile_loader.load_hw_specs()`, and live utilization probes feed into `live_util_probe.collect_live_util()`.

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|:---|:---|:---|
| Telemetry Collector API | `8091` | HTTP |
| Grafana | `3000` | HTTP (behind Caddy) |
| Caddy Reverse Proxy | `443` | HTTPS |

### Service Flow

1. **Agents** on each cluster node POST to `http://192.168.1.110:8091/api/ingest` every 30 seconds with averaged metrics.
2. **Inventory upserts** hit `/api/inventory` on boot and every 6-hour cycle.
3. **Event annotations** are pushed to `/api/events` by Raphael workflows and the `homelab-iac` Ansible callback plugin, enabling Grafana timeline annotations and AI time-window labeling.
4. **Grafana** reads `telemetry.db` directly (read-only) via the `frser-sqlite-datasource` plugin.
5. **Caddy** at `192.168.1.2` terminates TLS for `https://maynard-homelab.dev` and proxies to Grafana `:3000`.

### Key Paths

| Path | Role |
|:---|:---|
| `/mnt/telemetry-data/telemetry.db` | SQLite WAL database |
| `/opt/homelab-telemetry` | Agent/server install dir |
| `/opt/infra/pxe/cmdline.txt` | PXE kernel cmdline (quirks) |
| `telemetry_cfg/thresholds.json` | Metric scoring thresholds |
| `telemetry_cfg/node_metadata.json` | Per-node role/purpose metadata |
| `~/homelab-iac/profile_infra.yaml` | IaC node/service definitions |

### Integration Points

- **Raphael**: Queries `/api/nodes/<node_id>` for hardware specs during `REFRESH SPECS` operations; emits events via `/api/events`.
- **Ansible (`homelab-iac`)**: Callback plugin posts state-change events; `profile_infra.yaml` provides expected service definitions merged into topology payloads.
- **Grafana Dashboards**: Visualize `node_metrics` time-series and overlay `node_events` annotations for correlating workload activity with resource utilization.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes by logging changes to a separate file before committing. |
| **DMI** | Desktop Management Interface — standardized hardware identification data (manufacturer, serial, BIOS info) exposed by the motherboard. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB for faster storage; disabled here via quirks to avoid resets. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard; VL805 is a common Raspberry Pi variant. |
| **PXE** | Preboot Execution Environment — network booting protocol allowing diskless machines to load an OS image over the network. |
| **LBU** | Alpine Linux's `lbu` (lbu = Linux Boot USB

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:08 PM EST.*
