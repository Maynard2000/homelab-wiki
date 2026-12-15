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

The server listens on port `8091` and exposes a REST-style API:

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series metric rows |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state annotation |

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

Three tables structure the data:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Lightweight activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Topology & Payload Assembly

The `telemetry_payload.py` module orchestrates data collection and enrichment. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, producing a unified view of each node's role badge, purpose, and expected services. The `build_topology_json()` function reads the Ansible inventory (`INV_JSON`), applies threshold scoring from `telemetry_cfg/thresholds.json`, and optionally collects live utilization probes via `live_util_probe.collect_live_util()`.

### Grafana & Caddy

Grafana reads the SQLite database directly through the `frser-sqlite-datasource` plugin (no intermediate data source needed). Caddy at `192.168.1.2` terminates TLS and reverse-proxies `https://maynard-homelab.dev` to Grafana on `:3000`.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|:---|:---|:---|
| Telemetry Server | `8091` | `infra-pi-01` (`192.168.1.110`) |
| Grafana | `3000` | `infra-pi-01` |
| Caddy (TLS proxy) | `443` | `192.168.1.2` |

### Diskless Alpine Persistence

`infra-pi-01` runs diskless Alpine Linux with an mSATA USB bridge for storage. The telemetry agent and server code at `/opt/homelab-telemetry` are persisted into the Alpine netboot image via:

```bash
lbu include /opt/homelab-telemetry && lbu package
```

This bakes the configuration into the PXE-booted overlay so it survives reboots without a persistent root filesystem.

### USB mSATA Bridge Quirk

The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter on `infra-pi-01` requires a kernel quirk to disable UAS streams and prevent VL805 xHCI resets under write load. This is configured by adding:

```
usb-storage.quirks=174c:55aa:u
```

to `/opt/infra/pxe/cmdline.txt` in the PXE boot configuration.

### Data Flow Summary

1. Agents POST to `http://192.168.1.110:8091/api/ingest` every 30 seconds.
2. Raphael and Ansible workflows POST annotations to `/api/events`.
3. Hardware inventory is upserted via `/api/inventory` on boot and every 6 hours.
4. Grafana queries `telemetry.db` directly for dashboard panels.
5. Caddy proxies external access at `https://maynard-homelab.dev`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without locking the entire database. |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI (manufacturer, serial, RAM slots). |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain USB-to-SATA bridges; disabled here via kernel quirk. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless nodes to load their OS image. |
| **LBU** | LBU (Alpine's `lbu` tool) — manages the local backup overlay in diskless Alpine, persisting config changes into the boot image. |
| **VRAM** | Video RAM — memory dedicated to GPU workloads; tracked here for AI right-sizing decisions. |
| **TLA** | Three-Letter Acronym — shorthand abbreviation like WAL or PXE. |
| **Hub-and-spoke** | Architecture where all agents (spokes) report to a central server (hub) rather than peer-to-peer. |
| **Rolling average** | A metric computed over a sliding time window (here 30s) to smooth out instantaneous spikes. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3.x

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:25 PM EST.*
