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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second rolling windows before being POSTed to the collector at `infra-pi-01:8091`.

### Telemetry Payload Builder

The `telemetry_payload.py` script in `lab-runner` assembles topology and metric payloads for the dashboard. It merges data from several sources:

| Source | Path | Role |
|:---|:---|:---|
| Inventory JSON | `INV_JSON` | Node list & hardware specs |
| Thresholds | `telemetry_cfg/thresholds.json` | Alert thresholds |
| Node metadata | `telemetry_cfg/node_metadata.json` | Role badges, purpose |
| Infra profile | `~/homelab-iac/profile_infra.yaml` | Expected services |

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto the static node metadata, ensuring expected-services lists stay in sync with Ansible-defined units. The `build_topology_json()` function produces the full topology payload consumed by the UI, optionally including live utilization probes via `collect_live_util`.

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses three tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Collector API (`:8091`)

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | All enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series metrics |
| `POST` | `/api/inventory` | Upsert hardware inventory |
| `POST` | `/api/ingest` | Insert 30s metric sample |
| `POST` | `/api/events` | Record activity annotation |

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboards |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → Grafana |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives power cycles on diskless nodes.

### Grafana Integration

Grafana reads directly from the SQLite database using the `frser-sqlite-datasource` plugin (no intermediate API layer for reads). Caddy at `192.168.1.2` terminates TLS for `https://maynard-homelab.dev` and proxies to Grafana on `:3000`.

### Ansible & Raphael Integration

The `homelab-iac` Ansible callback plugin emits events to `/api/events`, allowing deployment actions to appear as annotations on Grafana dashboards. Raphael uses `/api/nodes/<id>` for hardware spec refreshes (`REFRESH SPECS` command) and `/api/events` for workflow state-change labeling, enabling AI-driven time-window correlation during right-sizing analysis.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, improving performance for read-heavy workloads. |
| **DMI** | Desktop Management Interface — a standard for extracting hardware information (manufacturer, serial, BIOS) from a machine's firmware. |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain USB-to-SATA bridge chips; disabled here via kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3.x host controller standard; VL805 is a common chip that can reset under load. |
| **PXE** | Preboot Execution Environment — a method of booting a machine over the network without a local disk, used for diskless Alpine Pis. |
| **LBU** | Alpine Linux's `lbu` (lbu = "Local Backup Utility") tool for persisting changes to the diskless overlay into a commit archive. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from the initial letters of each word (e.g., RAM, CPU). |
| **VRAM** | Video RAM — dedicated memory on a GPU used for framebuffers, textures, and compute workloads. |
| **IOPS** | Input/Output Operations Per Second — a

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:17 AM EST.*
