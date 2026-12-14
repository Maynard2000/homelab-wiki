# homelab-telemetry

## Purpose & Architecture

The `homelab-telemetry` project is a lightweight, zero-dependency telemetry pipeline designed for workload correlation and AI right-sizing across a mixed fleet of x86 Ubuntu nodes, NVIDIA Jetson boards, and diskless Alpine Raspberry Pis. It collects hardware metrics, stores them in a SQLite WAL-mode database, and surfaces them through Grafana dashboards accessible at `https://maynard-homelab.dev`.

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

Each node runs a lightweight Python agent that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second windows before being POSTed to the collector at `/api/ingest`.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Purpose |
|:------|:--------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30-second rolling averages (`cpu_pct`, `ram_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`). |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations. |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + latest hardware inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch hardware inventory for a single node |
| `GET` | `/api/series?mins=60` | Query recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory for a node |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity or state-change annotation span |

### Topology & Payload Builder

The `lab-runner/telemetry_payload.py` module orchestrates topology-aware telemetry. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, producing a unified view of each node's role badge, purpose, and expected services. The `build_topology_json()` function reads the Ansible inventory (`INV_JSON`), loads scoring thresholds from `telemetry_cfg/thresholds.json`, and optionally collects live utilization probes via `live_util_probe.collect_live_util`.

## Deployment & Wiring

### Ports & Network

| Host | Port | Service |
|:-----|:-----|:--------|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboard |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → `maynard-homelab.dev` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot artifact, ensuring telemetry state survives reboots on diskless nodes.

### Key Configuration Files

| File | Role |
|:-----|:-----|
| `telemetry_cfg/thresholds.json` | Scoring thresholds for node health evaluation |
| `telemetry_cfg/node_metadata.json` | Per-node role badges, purpose, expected services |
| `homelab-iac/profile_infra.yaml` | Infrastructure node definitions and service mappings |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, improving performance for read-heavy workloads. |
| **DMI** | Desktop Management Interface — a standard for hardware identification data (manufacturer, serial, RAM slots) exposed by the BIOS/UEFI. |
| **UAS** | USB Attached SCSI — a protocol enabling higher USB storage throughput; disabled here via quirks to avoid xHCI controller resets. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3.x host controller standard. |
| **PXE** | Preboot Execution Environment — a protocol for booting machines over the network without local storage. |
| **LBU** | Alpine Linux's `lbu` (lbu = "Local Backup Utility") — manages the diskless overlay, persisting changes into the boot image. |
| **VRAM** | Video RAM — dedicated memory on a GPU, tracked here for AI workload right-sizing. |
| **RAG** | Retrieval-Augmented Generation — a technique combining retrieval of relevant documents with LLM generation; referenced in knowledge context. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation like CPU, RAM, or GPU. |
| **Caddy** | A web server acting as a reverse proxy, terminating TLS and forwarding requests to Grafana. |
| **SQLite** | A self-contained, file-based relational database engine requiring no separate server process. |
| **Grafana** | An open-source dashboard platform for visualizing time-series data. |
| **frser-sqlite-datasource** | A Grafana plugin enabling direct SQL queries against SQLite databases without an intermediary API. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:23 AM EST.*
