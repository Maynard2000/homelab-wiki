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

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The `telemetry_payload.py` script in the `lab-runner` project orchestrates topology-aware telemetry assembly. It pulls from several sources:

- **`INV_JSON`** — node inventory from the topology module.
- **`THRESH_JSON`** (`telemetry_cfg/thresholds.json`) — scoring thresholds for metric evaluation.
- **`META_JSON`** (`telemetry_cfg/node_metadata.json`) — per-node role badges, purpose descriptions, and expected services.
- **`profile_infra.yaml`** (`~/homelab-iac/profile_infra.yaml`) — infrastructure profile that merges additional expected services into node metadata at runtime.

The `_merged_meta()` function combines static metadata with live service definitions from the Ansible infrastructure profile, ensuring the telemetry payload reflects current expected services per node. The `build_topology_json()` function assembles the full topology view, optionally collecting live utilization probes via `collect_live_util` and computing node health scores via `eval_thresholds`.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|:-----|:-----|:--------|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboards |
| `192.168.1.2` (Caddy) | `:443` | Reverse proxy → `maynard-homelab.dev` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry state survives diskless reboots.

### Integration Points

- **Raphael workflows** emit events via `POST /api/events` for AI time-window labeling and Grafana annotation overlays.
- **`homelab-iac` Ansible callback plugin** records state-change events during playbook runs, correlating infrastructure changes with metric anomalies.
- **Grafana** reads SQLite directly (no intermediate API layer), keeping the read path minimal and avoiding additional service dependencies.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without blocking, ideal for telemetry ingestion alongside dashboard reads. |
| **DMI** | Desktop Management Interface — standardized hardware identification data (manufacturer, serial, board info) exposed by the BIOS/UEFI. |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain USB-to-SATA bridge chips under load; disabled here via kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard; VL805 is a common chip on Raspberry Pi boards. |
| **PXE** | Preboot Execution Environment — network booting protocol used here for diskless Alpine Pi nodes. |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless Alpine installations. |
| **VRAM** | Video RAM — dedicated memory on a GPU; tracked here for AI workload right-sizing decisions. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput used to characterize disk activity. |
| **TLA** | Three-Letter Acronym — the convention used in this section to define shorthand terms. |
| **Hub-and-Spoke** | A network topology where all agents (spokes) report to a central server (hub), simplifying collection and storage. |
| **Rolling Average** | A statistical window that averages samples over a

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:35 AM EST.*
