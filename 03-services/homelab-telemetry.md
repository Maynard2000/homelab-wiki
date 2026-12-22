# homelab-telemetry

## Purpose & Architecture

The `homelab-telemetry` project is a lightweight, zero-dependency telemetry pipeline built for workload correlation and AI right-sizing across a mixed fleet of x86 Ubuntu nodes, NVIDIA Jetson boards, and diskless Alpine Raspberry Pis. It collects hardware metrics, stores them in a SQLite WAL-mode database, and surfaces them through Grafana dashboards accessible at `https://maynard-homelab.dev`.

### Architecture Overview

The system follows a three-tier hub-and-spoke model:

1. **Telemetry Agents** run on every cluster node as a Python stdlib-only service. They sample system metrics at 2-second intervals and emit 30-second rolling averages via [HTTP](/glossary#http) POST to the central collector.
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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are coalesced into 30-second rolling averages and POSTed to the collector at `:8091`.

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` contains three tables:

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

### Payload Builder (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` assembles topology-aware telemetry payloads. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, producing enriched inventory entries with `role_badge`, `purpose`, and `expected_services`. It also loads evaluation thresholds from `telemetry_cfg/thresholds.json` and hardware profiles via `hw_profile_loader` for AI right-sizing analysis.

## Deployment & Wiring

### Key Hosts & Ports

| Host | Role | Ports |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | Telemetry server + collector | `:8091` (API), `:3000` (Grafana) |
| Caddy proxy (`192.168.1.2`) | TLS termination & reverse proxy | `:443` → Grafana |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

### Integration Points

- **Raphael workflows** POST to `/api/events` to annotate deployment windows and state changes.
- **Ansible callback plugin** (`homelab-iac`) emits event annotations automatically during playbook runs.
- **Grafana dashboards** read `node_metrics` and `node_events` directly from SQLite for real-time visualization and historical correlation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journaling mode that allows concurrent readers and a single writer without blocking, ideal for telemetry ingestion alongside dashboard queries. |
| **DMI** | Desktop Management Interface — standardized hardware identification data (manufacturer, model, serial) exposed by the BIOS/UEFI. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB for faster storage; disabled here via quirk to avoid xHCI controller resets. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard; the VL805 chip on Raspberry Pi implements this. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless Alpine Pis to load their OS image over the LAN. |
| **lbu** | Alpine's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless Alpine systems, saving config changes across reboots. |
| **VRAM** | Video RAM — dedicated memory on a GPU; monitored here for AI workload right-sizing decisions. |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication; terminated at the Caddy reverse proxy. |
| **Stdlib-only** | Python code using only the standard library with no external pip dependencies, minimizing attack surface and deployment complexity. |
| **Hub-and-spoke** | A topology where all agents (spokes) send data to a central server (hub), simplifying collection and storage at the cost of a single point of failure. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:34 AM EST.*
