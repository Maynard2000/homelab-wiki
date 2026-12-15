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

### Telemetry Server & Collector API

The server on `infra-pi-01` listens on port `8091` and exposes a REST-style API under `/telemetry-api/*`:

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series metric rows |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses WAL mode and contains three core tables:

- **`node_inventory`**: Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`**: 30-second rolling averages including `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, and `top_mem_proc`.
- **`node_events`**: Lightweight activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Payload Construction (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` builds topology-aware JSON payloads. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, enriching each node entry with `role_badge`, `purpose`, and `expected_services`. It also loads hardware profiles via `hw_profile_loader` and applies evaluation thresholds from `telemetry_cfg/thresholds.json` to compute per-node health scores.

## Deployment & Wiring

### Ports & Services

| Host | Service | Port |
|------|---------|------|
| `infra-pi-01` (`192.168.1.110`) | telemetry-server | `8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `3000` |
| `192.168.1.2` | Caddy reverse proxy | `443` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot artifact, ensuring telemetry survives diskless reboots.

### Grafana Integration

Grafana reads directly from the SQLite database using the `frser-sqlite-datasource` plugin (no intermediate data source required). The Caddy reverse proxy at `192.168.1.2` terminates TLS for `https://maynard-homelab.dev` and forwards dashboard traffic to Grafana on port `3000`.

### Ansible & Raphael Integration

The `homelab-iac` Ansible callback plugin emits events to `POST /api/events`, creating annotation spans in Grafana that correlate deployment activity with metric changes. Raphael uses `GET /api/nodes/<node_id>` for hardware spec refreshes (`REFRESH SPECS` command) and `POST /api/events` to label AI right-sizing analysis windows.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without blocking, ideal for telemetry ingestion alongside dashboard reads. |
| **DMI** | Desktop Management Interface — a standard for reporting hardware information (motherboard, BIOS, memory slots) exposed by the system firmware. |
| **UAS** | USB Attached SCSI — a protocol that can cause instability with certain USB-to-SATA bridges under load; disabled here via kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3.x host controller standard; VL805 is a common chip that can reset under write pressure. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless Alpine Pis to load their OS and telemetry overlay. |
| **LBU** | Alpine Linux's `lbu` (lbu = local backup utility) — manages the diskless overlay, persisting files across reboots into the boot artifact. |
| **VRAM** | Video RAM — dedicated memory on a GPU; tracked here for AI workload right-sizing decisions. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from initial letters (e.g., CPU, RAM, GPU). |
| **Hub-and-Spoke** | A network topology where all agents (spokes) report to a central server (hub), simplifying collection and reducing mesh complexity. |
| **Rolling Average** | A statistical technique where each data point is the mean of the last N samples, smoothing spikes for trend visibility. |
| **Stdlib-only** | Python code using only the standard library with no external pip dependencies, minimizing attack

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:14 PM EST.*
