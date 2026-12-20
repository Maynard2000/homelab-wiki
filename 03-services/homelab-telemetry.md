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

The `lab-runner` module `telemetry_payload.py` assembles topology and telemetry payloads for AI consumption. It merges node metadata from two sources:

- **`telemetry_cfg/node_metadata.json`** — static per-node metadata (role badge, purpose, expected services).
- **`homelab-iac/profile_infra.yaml`** — live Ansible-defined service lists, merged at runtime via `_merged_meta()`.

It also loads hardware specs via `hw_profile_loader`, evaluation thresholds from `telemetry_cfg/thresholds.json`, and live utilization probes from `live_util_probe`. The `build_topology_json()` function produces a full cluster snapshot combining inventory, thresholds, metadata, and (optionally) live telemetry.

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE-booted Alpine image, ensuring telemetry survives reboots on diskless nodes.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|:---|:---|:---|
| Telemetry Collector API | `8091` | `infra-pi-01` (`192.168.1.110`) |
| Grafana | `3000` | `infra-pi-01` (`192.168.1.110`) |
| Caddy Reverse Proxy | `443` | `192.168.1.2` |

### Data Flow

1. Agents POST to `http://192.168.1.110:8091/api/ingest` every 30 seconds.
2. Raphael and Ansible workflows POST annotations to `/api/events`.
3. Grafana reads `telemetry.db` directly (read-only) via the `frser-sqlite-datasource` plugin.
4. Caddy at `192.168.1.2` terminates TLS for `https://maynard-homelab.dev` and proxies to Grafana `:3000`.

### Persistence & Recovery

On `infra-pi-01`, the SQLite database lives on the USB mSATA mount at `/mnt/telemetry-data/`. WAL mode ensures concurrent reads (Grafana) do not block writes (collector). The diskless Alpine nodes persist their telemetry agent configuration through Alpine's `lbu` (Local Backup) mechanism, packaging changes into the PXE-booted overlay image.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows simultaneous reads and writes without locking conflicts. |
| **DMI** | Desktop Management Interface — standardized hardware identification data (manufacturer, serial, board info) exposed by the BIOS/UEFI. |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain USB-to-SATA bridges; disabled here via kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3.x host controller standard. |
| **PXE** | Preboot Execution Environment — network booting protocol used to boot diskless nodes. |
| **LBU** | Local Backup Utility — Alpine Linux tool that persists configuration changes into a bootable overlay archive. |
| **VRAM** | Video RAM — dedicated memory on a GPU, tracked here for AI workload sizing. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput. |
| **TLS** | Transport Layer Security — encryption protocol terminating at Caddy for HTTPS access. |
| **Hub-and-Spoke** | Architecture where all agents (spokes) report to a central server (hub) rather than peer-to-peer. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:39 AM EST.*
