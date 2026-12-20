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

The `lab-runner` module `telemetry_payload.py` orchestrates topology-aware telemetry payloads. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, producing enriched topology JSON. Key imports include:

- `topology.py` — inventory JSON and `collect_telemetry()`
- `eval_thresholds.py` — `load_json`, `score_metric`, `compute_node_health`
- `hw_profile_loader.py` — `load_hw_specs`
- `live_util_probe.py` — `collect_live_util`

The `_merged_meta()` function defaults each node to `role_badge: "WORKER"` with purpose `"Cluster node."` and an empty `expected_services` list, then augments it with services defined in `profile_infra.yaml`.

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`):** The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence:** Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot image, ensuring telemetry survives power cycles on diskless nodes.

## Deployment & Wiring

### Ports

| Service | Port | Role |
|:---|:---|:---|
| Telemetry Server | `8091` | Ingest + API |
| Grafana | `3000` | Dashboard UI |
| Caddy | `443` | TLS reverse proxy |

### Key Paths

| Path | Purpose |
|:---|:---|
| `/mnt/telemetry-data/telemetry.db` | SQLite WAL database |
| `/opt/homelab-telemetry` | Agent + server code |
| `telemetry_cfg/thresholds.json` | Alert thresholds |
| `telemetry_cfg/node_metadata.json` | Node roles & purposes |
| `~/homelab-iac/profile_infra.yaml` | Service definitions per node |

### Data Flow

1. Agent samples at 2s → averages over 30s → `POST /api/ingest` to `infra-pi-01:8091`.
2. Raphael and Ansible emit annotations via `POST /api/events`.
3. Grafana queries `telemetry.db` directly (read-only) using the `frser-sqlite-datasource` plugin.
4. Caddy at `192.168.1.2` terminates TLS and proxies `https://maynard-homelab.dev` to Grafana.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, preventing lock contention. |
| **DMI** | Desktop Management Interface — standardized data about hardware (motherboard, BIOS, memory slots) exposed by the firmware. |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain USB-to-SATA bridges; disabled here via kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3.x host controller standard. |
| **PXE** | Preboot Execution Environment — network booting protocol used to boot diskless nodes. |
| **LBU** | Alpine's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless Alpine Linux systems. |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication (HTTPS). |
| **VRAM** | Video RAM — dedicated memory on a GPU, tracked here for AI workload right-sizing. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage performance. |
| **stdlib** | Python Standard Library — the built-in modules shipped with Python, requiring no external packages. |
| **Hub-and-spoke** | A topology where all nodes (spokes) report to a central server

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:25 PM EST.*
