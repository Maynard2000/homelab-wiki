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
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, NIC speeds); upserted on boot and every 6 hours |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `ram_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc` |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) for Grafana annotations and AI time-window labeling |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + latest inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Single-node hardware inventory (Raphael `REFRESH SPECS`) |
| `GET` | `/api/series?mins=60` | Recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory for a node |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity or state-change annotation span |

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The payload builder orchestrates topology-aware telemetry collection. It merges node metadata from two sources:

- **`telemetry_cfg/node_metadata.json`** — base metadata (role badge, purpose, expected services).
- **`homelab-iac/profile_infra.yaml`** — infrastructure profile defining services per node; the `_merged_meta()` function overlays defined services onto the base metadata.

Key modules imported by the payload builder:

| Module | Role |
|:-------|:-----|
| `topology` | Reads `INV_JSON`, calls `collect_telemetry()` |
| `eval_thresholds` | Loads thresholds, scores metrics, computes node health |
| `hw_profile_loader` | Loads hardware spec profiles |
| `live_util_probe` | Collects live utilization data |

The `build_topology_json(live=False)` function assembles the full topology payload by reading the inventory JSON, loading thresholds from `telemetry_cfg/thresholds.json`, merging metadata, and optionally collecting live telemetry.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|:-----|:-----|:--------|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana (read-only SQLite) |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → `maynard-homelab.dev` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

### Configuration Files

| Path | Purpose |
|:-----|:--------|
| `telemetry_cfg/thresholds.json` | Alert/scoring thresholds per metric |
| `telemetry_cfg/node_metadata.json` | Base node metadata (role, purpose, services) |
| `~/homelab-iac/profile_infra.yaml` | Infra profile; merged into node metadata at runtime |

### Integration Points

- **Raphael workflows** emit events via `POST /api/events` for Grafana annotation overlays.
- **`homelab-iac` Ansible callback plugin** records state-change markers into `node_events` for automated deployment tracking.
- **Grafana** reads `node_metrics` and `node_events` directly from SQLite (no intermediate API layer), keeping the read path zero-latency.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, preventing lock contention between the collector and Grafana. |
| **DMI** | Desktop Management Interface — a standard for reporting hardware information (motherboard, BIOS, memory slots) exposed by the kernel via `dmidecode`. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here via kernel quirk to avoid xHCI controller resets on the ASMedia bridge. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard; the VL805 chip on Raspberry Pi implements this. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless Alpine Pis to load their OS image from `infra-pi-01`. |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless Alpine systems, saving config changes across reboots. |
| **VRAM** | Video RAM — dedicated memory on a GPU; tracked here to monitor AI workload memory pressure on Jetson and discrete GPU nodes. |
| **Rolling Average** | A statistical window that continuously

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:47 AM EST.*
