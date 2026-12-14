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

### Collector API (`:8091` / `/telemetry-api/*`)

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

The `build_topology_json()` function in `lab-runner/telemetry_payload.py` assembles a live topology view by merging:

- **`INV_JSON`** — the node inventory file listing all cluster nodes.
- **`thresholds.json`** (`telemetry_cfg/thresholds.json`) — per-metric scoring thresholds used by `score_metric()` and `compute_node_health()`.
- **`node_metadata.json`** (`telemetry_cfg/node_metadata.json`) — per-node role badges, purpose strings, and expected services.
- **`profile_infra.yaml`** (`~/homelab-iac/profile_infra.yaml`) — infrastructure profile that augments node metadata with defined services from the `homelab-iac` project.

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto the base `node_metadata.json`, ensuring expected-services lists stay in sync with Ansible-defined units. When `live=True`, it calls `collect_telemetry()` and `collect_live_util()` to pull real-time utilization probes alongside static topology data.

## Deployment & Wiring

### Ports & Services

| Hostname (`IP`) | Service | Port |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | telemetry-server | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `:3000` |
| Caddy proxy (`192.168.1.2`) | Reverse proxy | `:443` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry agent code survives diskless reboots.

### Data Flow Summary

1. Agents POST 30-second averaged metrics to `POST /api/ingest` on `infra-pi-01:8091`.
2. Agents POST hardware inventory on boot and every 6 hours to `POST /api/inventory`.
3. Raphael and Ansible workflows emit event annotations via `POST /api/events`.
4. Grafana reads `telemetry.db` directly (read-only) via the `frser-sqlite-datasource` plugin.
5. Caddy at `192.168.1.2` terminates TLS for `https://maynard-homelab.dev` and proxies to Grafana `:3000`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without blocking, ideal for telemetry ingest alongside dashboard reads. |
| **DMI** | Desktop Management Interface — standardized hardware identification data (manufacturer, model, serial) exposed by the BIOS/UEFI, read via `dmidecode`. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB for faster storage; disabled here via kernel quirk to avoid xHCI controller resets. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard; the VL805 chip on Raspberry Pi implements this. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless Alpine Pis to load their OS and telemetry agent on startup. |
| **lbu** | Alpine's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless Alpine systems, saving config and packages across reboots. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from initial letters (e.g., RAM, NIC, DMI). |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:52 AM EST.*
