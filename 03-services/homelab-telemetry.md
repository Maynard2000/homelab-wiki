# homelab-telemetry

## Purpose & Architecture

The `homelab-telemetry` project is a lightweight, zero-dependency telemetry pipeline built for workload correlation and AI right-sizing across a mixed fleet of x86 Ubuntu nodes, NVIDIA Jetson boards, and diskless Alpine Raspberry Pis. It collects hardware metrics, stores them in a SQLite WAL-mode database, and surfaces them through Grafana dashboards accessible at `https://maynard-homelab.dev`.

### Architecture Overview

The system follows a three-tier hub-and-spoke model:

1. **[Telemetry](/glossary#telemetry) Agents** run on every cluster node as a Python stdlib-only service. They sample system metrics at 2-second intervals and emit 30-second rolling averages via HTTP POST to the central collector.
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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals. Every 30 seconds it computes rolling averages and POSTs them to the collector at `/api/ingest`.

### Telemetry Payload Builder

The `telemetry_payload.py` script in `lab-runner` assembles topology-aware JSON payloads. It merges data from multiple sources:

| Source | Path | Role |
|:---|:---|:---|
| Inventory | `INV_JSON` | Node list & hardware specs |
| Thresholds | `telemetry_cfg/thresholds.json` | Alert thresholds |
| Node metadata | `telemetry_cfg/node_metadata.json` | Roles & services |
| Infra profile | `~/homelab-iac/profile_infra.yaml` | Service definitions |

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto `node_metadata.json`, ensuring each node entry carries an accurate `role_badge`, `purpose`, and `expected_services` list. The `build_topology_json()` function produces a full topology snapshot, optionally including live telemetry via `collect_live_util`.

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses three tables:

| Table | Contents |
|:---|:---|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `ram_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change spans (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) for Grafana annotations and AI time-window labeling. |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | All enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series rows |
| `POST` | `/api/inventory` | Upsert hardware inventory |
| `POST` | `/api/ingest` | Insert 30s metric sample |
| `POST` | `/api/events` | Record annotation span |

## Deployment & Wiring

### Ports & Services

| Hostname | Service | Port |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | telemetry-server | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `:3000` |
| Caddy proxy (`192.168.1.2`) | Reverse proxy | `:443` |

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`):** The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence:** Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot image, ensuring telemetry state survives diskless reboots.

### Data Flow Summary

1. Agents sample at 2s, average over 30s, POST to `infra-pi-01:8091/api/ingest`.
2. Inventory upserts hit `/api/inventory` on boot and every 6 hours.
3. Raphael workflows and the `homelab-iac` Ansible callback plugin emit events via `/api/events` for Grafana annotation overlays.
4. Grafana reads `telemetry.db` directly (read-only) and is exposed externally through Caddy at `https://maynard-homelab.dev`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes without locking. |
| **DMI** | Desktop Management Interface — firmware data source for hardware identification (motherboard, RAM slots, serial numbers). |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here via quirk to avoid xHCI resets. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard. |
| **PXE** | Preboot Execution Environment — network boot protocol used for diskless Alpine nodes. |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless/alpine systems. |
| **VRAM** | Video RAM — dedicated memory on a GPU, tracked for AI workload right-sizing. |
| **IOPS** | Input/Output Operations Per Second — a storage performance metric. |
| **TLD** | Top-Level Domain — the `.dev` suffix in `maynard-homelab.dev`. |
| **Hub-and-spoke** | A topology where all agents (spokes) report to a central server (hub), simplifying collection and storage. |
| **Rolling average** | A statistical mean computed over a sliding time window (here, 30 seconds) to smooth noisy instantaneous samples. |
| **Ansible callback plugin** | A hook in Ansible that fires on task completion, used here to emit telemetry events automatically. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:32 PM EST.*
