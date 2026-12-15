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

Each node runs a lightweight Python agent that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second windows before being POSTed to the collector at `/api/ingest`. The agent uses only Python standard library modules—no pip dependencies—ensuring it runs on diskless Alpine Pis and Jetson boards without additional package management.

### Telemetry Server & Collector API

The server on `infra-pi-01` listens on port `8091` and exposes the following endpoints:

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series across nodes |
| `POST` | `/api/inventory` | Upsert static hardware specs |
| `POST` | `/api/ingest` | Insert 30s averaged metric |
| `POST` | `/api/events` | Record activity annotation span |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses WAL mode and contains three tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Lightweight activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Topology & Payload Assembly

The `lab-runner/telemetry_payload.py` module builds topology JSON by merging:

- **`INV_JSON`** — Node inventory from the topology module.
- **`thresholds.json`** (`telemetry_cfg/`) — Alert thresholds for metric scoring.
- **`node_metadata.json`** (`telemetry_cfg/`) — Per-node role badges, purpose strings, and expected services.
- **`profile_infra.yaml`** (`~/homelab-iac/`) — Infrastructure profile defining services per node; merged into metadata to auto-populate `expected_services`.

The `build_topology_json(live=True)` function calls `collect_telemetry()` for real-time data, scores metrics against thresholds via `eval_thresholds`, computes node health, and enriches with hardware profiles from `hw_profile_loader` and live utilization probes from `live_util_probe`.

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

## Deployment & Wiring

### Ports & Services

| Service | Host | Port | Protocol |
|---------|------|------|----------|
| Telemetry Server | `infra-pi-01` (`192.168.1.110`) | 8091 | HTTP |
| Grafana | `infra-pi-01` (`192.168.1.110`) | 3000 | HTTP |
| Caddy Reverse Proxy | `caddy` (`192.168.1.2`) | 443 | HTTPS |

### Data Flow

1. Agents POST to `http://192.168.1.110:8091/api/ingest` every 30 seconds.
2. Agents POST inventory to `/api/inventory` on boot and every 6 hours.
3. Raphael and Ansible emit events via `POST /api/events` for workflow annotations.
4. Grafana queries `telemetry.db` directly (read-only) using the `frser-sqlite-datasource` plugin.
5. Caddy at `192.168.1.2` terminates TLS for `https://maynard-homelab.dev` and proxies to Grafana `:3000`.

### Persistence & Recovery

On diskless Alpine nodes, the telemetry agent lives in `/opt/homelab-telemetry` and is baked into the Alpine Local Backup (ALB) overlay via `lbu`. The PXE boot cmdline includes the USB quirk string to ensure the mSATA storage device remains stable under telemetry write load. The SQLite WAL database resides on persistent ext4 storage mounted at `/mnt/telemetry-data/`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — standardized hardware identification data |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain bridge chips |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless nodes |
| **ALB / `lbu`** | Alpine Local Backup — Alpine's overlay persistence tool (`lbu` = the command) |
| **VRAM** | Video RAM — memory dedicated to GPU workloads |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:47 PM EST.*
