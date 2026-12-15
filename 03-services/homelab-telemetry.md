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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second windows before being POSTed to the collector at `:8091/api/ingest`.

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses WAL mode and contains three core tables:

| Table | Contents |
|:------|:---------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations. |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + latest inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch hardware inventory for one node |
| `GET` | `/api/series?mins=60` | Query recent time-series rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity/state-change annotation span |

### Telemetry Payload Builder (`lab-runner`)

The `lab-runner/telemetry_payload.py` module assembles topology and health data for Raphael. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `~/homelab-iac/profile_infra.yaml`, scoring metrics against thresholds in `telemetry_cfg/thresholds.json`. It pulls live utilization via `live_util_probe.collect_live_util` and hardware profiles via `hw_profile_loader.load_hw_specs`.

## Deployment & Wiring

### Ports & Services

| Host | Service | Port |
|:-----|:--------|:-----|
| `infra-pi-01` (`192.168.1.110`) | telemetry-server | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `:3000` |
| `192.168.1.2` | Caddy reverse proxy | `:443` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive at `/opt/infra/pxe/`.

### Data Flow Summary

1. Agents POST 30-second averaged metrics to `POST /api/ingest`.
2. Raphael and Ansible workflows emit annotations via `POST /api/events`.
3. Hardware inventory is upserted on boot and every 6 hours via `POST /api/inventory`.
4. Grafana queries `telemetry.db` directly through the `frser-sqlite-datasource` plugin.
5. Caddy at `192.168.1.2` terminates TLS and proxies `https://maynard-homelab.dev` to Grafana on `:3000`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without locking the entire database. |
| **DMI** | Desktop Management Interface — standardized data about hardware (motherboard, BIOS, memory slots) exposed by the system firmware. |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain USB-to-SATA bridges; disabled here via kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3.x host controller standard. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless nodes to load their OS. |
| **LBU** | Alpine Linux's `lbu` (lbu = "lbu backup utility") — manages the persistent overlay on diskless Alpine systems. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from initial letters (e.g., RAM, CPU). |
| **VRAM** | Video RAM — dedicated memory on a GPU used for framebuffers and compute workloads. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput. |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication (successor to SSL). |
| **Hub-and-spoke** | A network topology where all agents (spokes) communicate through a central server (hub). |
| **Rolling average** | A statistical mean calculated over a sliding time window, smoothing out short-term spikes. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:27 AM EST.*
