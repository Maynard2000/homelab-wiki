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
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling. |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + latest hardware inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch hardware inventory for a single node |
| `GET` | `/api/series?mins=60` | Query recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory for a node |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity or state-change annotation span |

### Payload Builder (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` assembles topology-aware telemetry payloads. It merges:

- **`INV_JSON`** — node inventory from `topology.py`
- **`thresholds.json`** — alert thresholds from `telemetry_cfg/`
- **`node_metadata.json`** — role badges, purpose, expected services
- **`profile_infra.yaml`** — live service definitions from `homelab-iac`

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto `node_metadata.json`, ensuring expected-services lists stay in sync with Ansible-defined units. The `build_topology_json(live=True)` function triggers `collect_live_util` for real-time utilization probes alongside historical telemetry.

## Deployment & Wiring

### Ports & Endpoints

| Host | Port | Service |
|:-----|:-----|:--------|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana (SQLite read-only) |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → `maynard-homelab.dev` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry state survives diskless reboots.

### Integration Points

- **Raphael workflows** POST to `/api/events` to annotate deployment windows and state changes.
- **`homelab-iac` Ansible callback plugin** emits events for playbook runs, enabling Grafana annotation overlays.
- **Grafana** reads `node_metrics` and `node_events` directly from SQLite via the `frser-sqlite-datasource` plugin—no intermediate API layer needed for dashboards.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, preventing lock contention. |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI (serial numbers, board info, memory slot details). |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain USB-to-SATA bridges; disabled here via kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3.x host controller standard; VL805 is a common Raspberry Pi USB controller chip. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless nodes to load their OS image. |
| **LBU** | Alpine Linux's `lbu` (lbu = local backup utility) — manages the persistent overlay on diskless Alpine systems. |
| **VRAM** | Video RAM — dedicated memory on a GPU, tracked here for AI workload sizing. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput. |
| **TLA** | Three-Letter Acronym — the shorthand abbreviations defined in this section. |
| **Hub-and-spoke** | A topology where all agents (spokes) report to a central server (hub), simplifying collection and storage. |
| **Rolling average** | A statistical mean computed over a sliding time window (here, 30 seconds) to smooth out instantaneous spikes. |
| **SQLite datasource** | A Grafana plugin (`frser-sqlite-datasource`) that queries SQLite databases directly without requiring a separate metrics backend like Prometheus. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:09 PM EST.*
