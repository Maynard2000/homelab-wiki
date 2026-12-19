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

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The `telemetry_payload.py` script in `lab-runner` assembles topology-aware telemetry payloads. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, producing enriched records that include `role_badge`, `purpose`, and `expected_services` per host. It leverages:

- `topology.py` — reads the Ansible inventory (`INV_JSON`) and calls `collect_telemetry()` for live or cached data.
- `eval_thresholds.py` — loads `telemetry_cfg/thresholds.json` to score metrics and compute node health.
- `hw_profile_loader.py` — loads hardware spec profiles for right-sizing comparisons.
- `live_util_probe.py` — collects live utilization probes when `live=True` is passed to `build_topology_json()`.

## Deployment & Wiring

### Ports & Services

| Host | Service | Port |
|:-----|:--------|:-----|
| `infra-pi-01` (`192.168.1.110`) | Telemetry Server | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `:3000` |
| `192.168.1.2` | Caddy Reverse Proxy | `:443` |

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`):** The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence:** Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry state survives diskless node reboots.

### Data Flow Summary

1. Agents POST 30-second averaged metrics to `infra-pi-01:8091/api/ingest`.
2. Raphael and Ansible workflows POST event annotations to `/api/events`.
3. Hardware inventory is upserted via `/api/inventory` on boot and every 6-hour cycle.
4. Grafana reads `telemetry.db` directly (read-only) and is exposed externally through Caddy at `https://maynard-homelab.dev`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without blocking, ideal for telemetry workloads. |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI (manufacturer, serial, RAM slot info). |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain USB-to-SATA bridges; disabled via kernel quirk here. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard; VL805 is a common chip with known reset issues under load. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless Alpine Pis to load their OS image. |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless Alpine installations. |
| **VRAM** | Video RAM — dedicated memory on a GPU; tracked here for AI workload right-sizing decisions. |
| **TLA** | Three-Letter Acronym — a shorthand term composed of initial letters (e.g., CPU, RAM, GPU). |
| **Hub-and-Spoke** | A network topology where all agents (spokes) report to a central server (hub), simplifying collection and management. |
| **Rolling Average** | A statistical mean computed over a sliding time window (here, 30 seconds) to smooth out instantaneous spikes. |
| **Stdlib-only** | Python code that uses only the standard library — no third-party pip packages — minimizing dependencies and attack surface. |
| **C

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:56 AM EST.*
