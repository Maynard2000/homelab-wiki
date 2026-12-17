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

### Collector API (`:8091` / `/telemetry-api/*`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + latest inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series metrics across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert a 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change annotation |

### Payload & Topology Assembly

The `telemetry_payload.py` module in `lab-runner` orchestrates payload construction. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, pulling expected services and role badges per host. Thresholds are loaded from `telemetry_cfg/thresholds.json`. Live telemetry is collected via `collect_telemetry()` from the `topology` module, and live utilization probes are handled by `live_util_probe.py`. Hardware specs are loaded through `hw_profile_loader.py`.

## Deployment & Wiring

### Ports & Endpoints

| Host | Port | Service |
|:-----|:-----|:--------|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana (read-only SQLite) |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → `maynard-homelab.dev` |

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`):** The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence:** Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot artifact, ensuring telemetry state survives diskless reboots.

### Key File Paths

| Path | Role |
|:-----|:-----|
| `/mnt/telemetry-data/telemetry.db` | SQLite WAL database |
| `/opt/homelab-telemetry` | Agent/server install on nodes |
| `telemetry_cfg/thresholds.json` | Alert/score thresholds |
| `telemetry_cfg/node_metadata.json` | Per-node role, purpose, services |
| `~/homelab-iac/profile_infra.yaml` | IaC node/service definitions |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes without locking |
| **DMI** | Desktop Management Interface — standardized hardware identification data (motherboard, BIOS, RAM slots) |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here to avoid xHCI resets |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless Alpine nodes |
| **IaC** | Infrastructure as Code — declarative management of infrastructure via tools like Ansible |
| **VRAM** | Video RAM — dedicated memory on a GPU |
| **GPU** | Graphics Processing Unit |
| **CPU** | Central Processing Unit |
| **NIC** | Network Interface Controller |
| **SQL** | Structured Query Language — the query language used by SQLite and Grafana dashboards |
| **HTTP** | HyperText Transfer Protocol — the request/response protocol used for telemetry ingestion |
| **JSON** | JavaScript Object Notation — lightweight data-interchange format used for configs and API payloads |
| **YAML** | YAML Ain't Markup Language — human-readable config format used in `profile_infra.yaml` |
| **Hub-and-spoke** | A topology where all nodes (spokes) report to a central server (hub) |
| **Rolling average** | A statistical mean over a sliding time window, smoothing out short spikes |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages persistent overlay changes on diskless systems |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:55 PM EST.*
