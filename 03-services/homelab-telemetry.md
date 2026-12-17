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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second rolling windows before being POSTed to the collector at `/api/ingest`.

### Telemetry Server & Collector API

The server on `infra-pi-01` listens on port `8091` and exposes a REST API under `/telemetry-api/*`:

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series across nodes |
| `POST` | `/api/inventory` | Upsert static hardware specs |
| `POST` | `/api/ingest` | Insert 30s averaged metric |
| `POST` | `/api/events` | Record activity annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses three tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Lightweight activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Payload Builder (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` orchestrates topology-aware telemetry assembly. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, scoring metrics against thresholds in `telemetry_cfg/thresholds.json`. The `_merged_meta()` function enriches each node entry with `role_badge`, `purpose`, and `expected_services` derived from the Ansible profile. The `build_topology_json()` function produces a full topology snapshot combining inventory, live telemetry (via `collect_telemetry()`), and per-node health scores (via `compute_node_health()`).

### Grafana & Caddy

Grafana reads the SQLite database directly through the `frser-sqlite-datasource` plugin. Caddy at `192.168.1.2` reverse-proxies traffic to Grafana on `:3000`, terminating TLS for `https://maynard-homelab.dev`.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|:---|:---|:---|
| Telemetry Server | `8091` | `infra-pi-01` |
| Grafana | `3000` | `infra-pi-01` |
| Caddy (TLS) | `443` | `192.168.1.2` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot artifact, ensuring telemetry survives diskless reboots.

### Key File Paths

| Path | Role |
|:---|:---|
| `/mnt/telemetry-data/telemetry.db` | SQLite WAL database |
| `/opt/homelab-telemetry` | Agent/server install dir |
| `telemetry_cfg/thresholds.json` | Metric scoring thresholds |
| `telemetry_cfg/node_metadata.json` | Per-node role/purpose |
| `~/homelab-iac/profile_infra.yaml` | Ansible service defs |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes by staging changes in a separate log file before committing. |
| **DMI** | Desktop Management Interface — a standard for reporting hardware info (manufacturer, serial, BIOS) exposed by the motherboard firmware. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB for faster storage; disabled here via quirk to avoid xHCI resets. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard; the VL805 chip is a common PCIe USB 3 controller. |
| **PXE** | Preboot Execution Environment — a protocol for booting machines over the network without a local disk. |
| **lbu** | `lbu` (LAPB Upgrade) — Alpine Linux's tool for committing changes to the diskless overlay so they persist across reboots. |
| **VRAM** | Video RAM — dedicated memory on a GPU used for framebuffers, textures, and compute workloads. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput counting read/write operations. |
| **TLS** | Transport Layer Security — the cryptographic protocol behind HTTPS, providing encrypted communication. |
| **stdlib** | Standard Library — Python's built-in modules requiring no external installation (no `pip install`). |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where retrieved documents supplement the model's context at inference time. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:52 AM EST.*
