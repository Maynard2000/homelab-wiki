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

### Collector API (`:8091` / `/telemetry-api/*`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + latest hardware inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch hardware inventory for a single node |
| `GET` | `/api/series?mins=60` | Query recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory for a node |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity or state-change annotation span |

### Payload & Topology Integration

The `telemetry_payload.py` module (in `lab-runner`) orchestrates topology-aware telemetry. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, producing a unified view of each node's role badge, purpose, and expected services. Key inputs:

- `telemetry_cfg/thresholds.json` — scoring thresholds for health evaluation
- `telemetry_cfg/node_metadata.json` — per-node role/purpose metadata
- `homelab-iac/profile_infra.yaml` — authoritative service definitions per node
- `INV_JSON` — node inventory from the topology module

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto the static metadata, ensuring Grafana dashboards and Raphael health checks always reflect the current desired state.

## Deployment & Wiring

### Ports & Network

| Host | Port | Role |
|:-----|:-----|:-----|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboard |
| Caddy (`192.168.1.2`) | `:443` | TLS reverse proxy → Grafana |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives node reboots on diskless Pis.

### Service Lifecycle

The telemetry server runs as a systemd unit on `infra-pi-01`. Agents on cluster nodes are deployed via `homelab-iac` Ansible playbooks and started as persistent services. The Ansible callback plugin emits `POST /api/events` annotations during playbook runs, giving Grafana timeline context for infrastructure changes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without locking the entire database. |
| **DMI** | Desktop Management Interface — standardized hardware identification data (manufacturer, serial, BIOS info) exposed by the motherboard. |
| **UAS** | USB Attached SCSI — a protocol that enables command queuing over USB but can cause instability on certain bridge chips; disabled here via kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard (Intel spec). |
| **PXE** | Preboot Execution Environment — network booting protocol used to boot diskless nodes without local storage. |
| **LBU** | Alpine Linux's `lbu` (lbu = "lbu backup") tool for committing changes to the diskless overlay into a persistent archive. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using exactly three letters (e.g., WAL, DMI, PXE). |
| **VRAM** | Video RAM — dedicated memory on a GPU used for framebuffers, textures, and compute workloads. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput expressed as discrete read/write operations. |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication (successor to SSL). |
| **Hub-and-spoke** | A network topology where all agents (spokes) communicate with a central server (hub) rather than peer-to-peer. |
| **Rolling average** | A statistical mean calculated over a sliding time window (here, 30 seconds), smoothing out instantaneous spikes. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:37 PM EST.*
