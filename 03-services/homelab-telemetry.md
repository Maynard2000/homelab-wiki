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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals, then emits a 30-second rolling average via `POST /api/ingest` to the collector.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:--|:--|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, NIC speeds); upserted on boot + every 6h |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `ram_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc` |
| `node_events` | Activity/state-change spans (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) for Grafana annotations and AI time-window labeling |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:--|:--|:--|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + latest inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Single-node hardware inventory (Raphael `REFRESH SPECS`) |
| `GET` | `/api/series?mins=60` | Recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert a 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change annotation span |

### Telemetry Payload Builder (`lab-runner`)

The `telemetry_payload.py` module in `lab-runner` orchestrates topology-aware telemetry assembly. It merges data from multiple sources:

- **`telemetry_cfg/thresholds.json`** — scoring thresholds for metric evaluation.
- **`telemetry_cfg/node_metadata.json`** — per-node role badges, purpose descriptions, and expected services.
- **`profile_infra.yaml`** (from `homelab-iac`) — infrastructure node definitions; services defined here are merged into `expected_services` for each node.
- **`topology.py`** — provides `INV_JSON` (inventory) and `collect_telemetry()` for live metric gathering.
- **`eval_thresholds.py`** — `score_metric()` and `compute_node_health()` for health scoring.
- **`hw_profile_loader.py`** — `load_hw_specs()` for hardware profile data.
- **`live_util_probe.py`** — `collect_live_util()` for real-time utilization snapshots.

The `build_topology_json(live=True)` function assembles a full topology snapshot combining inventory, thresholds, metadata, and live telemetry into a single JSON payload.

## Deployment & Wiring

### Ports & Endpoints

| Host | Port | Service |
|:--|:--|:--|
| `infra-pi-01` (`192.168.1.110`) | `8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `3000` | Grafana dashboard |
| Caddy (`192.168.1.2`) | `443` | Reverse proxy → `maynard-homelab.dev` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

### Integration Points

- **Raphael workflows** emit events via `POST /api/events` for Grafana annotation overlays.
- **`homelab-iac` Ansible callback plugin** records state-change events automatically during playbook runs.
- **`lab-runner`** pulls topology and telemetry data for AI right-sizing analysis and node health scoring.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:--|:--|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by firmware |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here for stability |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless nodes |
| **LBU** | Alpine Linux's `lbu` (lbu-commit/lbu-package) tool for persisting changes in diskless overlay filesystems |
| **VRAM** | Video RAM — dedicated memory on a GPU |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric |
| **NIC** | Network Interface Controller — hardware network adapter |
| **TLA** | Three-Letter Acronym — shorthand abbreviation (e.g., CPU, RAM) |
| **Hub-and-spoke** | Architecture where all nodes report to a central collector rather than peer-to-peer |
| **Rolling average** | A metric computed over a sliding time window (here, 30 seconds) to smooth spikes |
| **Right-sizing** | Matching workload resource allocation to actual demand to avoid over-provisioning |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:30 AM EST.*
