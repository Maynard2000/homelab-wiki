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

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:------|:---------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds); upserted on boot and every 6 hours |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc` |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) for Grafana annotations and AI time-window labeling |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + latest inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Single-node hardware inventory (Raphael `REFRESH SPECS`) |
| `GET` | `/api/series?mins=60` | Recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert a 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change annotation span |

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The `telemetry_payload.py` script in `lab-runner` assembles enriched topology payloads for Raphael and AI workflows. It merges data from multiple sources:

- **`INV_JSON`** — node inventory from the topology module.
- **`thresholds.json`** (`telemetry_cfg/thresholds.json`) — scoring thresholds for metric evaluation.
- **`node_metadata.json`** (`telemetry_cfg/node_metadata.json`) — per-node role badges, purpose strings, and expected services.
- **`profile_infra.yaml`** (`~/homelab-iac/profile_infra.yaml`) — infrastructure profile defining nodes and their declared services.

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto `node_metadata.json`, ensuring expected-services lists stay in sync with the Ansible-defined state. The `build_topology_json(live=True)` function calls `collect_telemetry()` for real-time data, scores metrics against thresholds via `eval_thresholds`, and computes per-node health with `compute_node_health`.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|:--------|:-----|:-----|
| Telemetry Collector API | `8091` | `infra-pi-01` (`192.168.1.110`) |
| Grafana | `3000` | `infra-pi-01` (`192.168.1.110`) |
| Caddy Reverse Proxy | `443` | `192.168.1.2` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot artifact, ensuring telemetry state survives diskless reboots.

### Grafana Integration

Grafana reads directly from the SQLite database using the `frser-sqlite-datasource` plugin (no intermediate data source needed). Caddy at `192.168.1.2` reverse-proxies `https://maynard-homelab.dev` to Grafana on `:3000`, providing TLS termination and public-facing access.

### Ansible & Raphael Integration

The `homelab-iac` Ansible callback plugin emits events to `POST /api/events`, enabling Grafana annotation overlays for deployment windows. Raphael workflows consume `GET /api/nodes/<node_id>` for hardware spec refreshes and `GET /api/series` for time-window metric queries during AI right-sizing analysis.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — standardized hardware identification data (motherboard, BIOS, RAM slots) |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here to avoid xHCI resets |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless Alpine nodes |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless systems |
| **VRAM** | Video RAM — dedicated memory on a GPU |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS |
| **Raphael** | The AI assistant that consumes telemetry APIs for right-sizing and node health analysis |
| **Hub-and-spoke** | Architecture where all agents (spokes) report to a central server (hub) |
| **Rolling average** | A metric computed over a sliding time window (here, 30 seconds) to smooth spikes |

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:32 AM EST.*
