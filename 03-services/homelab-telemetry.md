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

The server on `infra-pi-01` listens on port `8091` and exposes a REST API:

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes |
| `GET` | `/api/nodes/<id>` | Single node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series metrics |
| `POST` | `/api/inventory` | Upsert static hardware specs |
| `POST` | `/api/ingest` | Insert 30s averaged metric |
| `POST` | `/api/events` | Record activity annotations |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses three tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Lightweight activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Payload Construction (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` builds topology-aware JSON payloads by merging:

- **`telemetry_cfg/thresholds.json`** — Metric scoring thresholds.
- **`telemetry_cfg/node_metadata.json`** — Per-node role badges, purpose, and expected services.
- **`homelab-iac/profile_infra.yaml`** — Infrastructure profile defining services per node (merged into metadata at runtime).
- **`topology.py`** — Inventory JSON and live telemetry collection.
- **`hw_profile_loader.py`** — Hardware spec profiles.
- **`live_util_probe.py`** — Live utilization probes.

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto `node_metadata.json`, ensuring expected services stay in sync with Ansible-defined state.

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot image.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|------|------|---------|
| `infra-pi-01` (`192.168.1.110`) | `8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `3000` | Grafana dashboards |
| Caddy (`192.168.1.2`) | `443` | Reverse proxy → Grafana |

### Data Flow

1. Agents POST to `http://192.168.1.110:8091/api/ingest` every 30 seconds.
2. Raphael and Ansible emit events via `POST /api/events`.
3. Grafana reads `telemetry.db` directly (read-only) via the `frser-sqlite-datasource` plugin.
4. Caddy terminates TLS at `maynard-homelab.dev` and proxies to Grafana on `:3000`.

### Persistence & Boot

On `infra-pi-01` (diskless Alpine), the telemetry service and its configuration live at `/opt/homelab-telemetry` and are baked into the PXE boot image via `lbu`. The SQLite database resides on the USB mSATA mount at `/mnt/telemetry-data/`, surviving reboots independently of the Alpine overlay.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads while a write is in progress. |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here to avoid xHCI resets. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard. |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless nodes. |
| **LBU** | Alpine's `lbu` (lbu = local backup utility) — manages the persistent overlay on diskless Alpine systems. |
| **TLA** | Three-Line Algorithm or more commonly "Three-Letter Acronym" — shorthand abbreviations for technical terms. |
| **VRAM** | Video RAM — dedicated memory on a GPU used for framebuffers and compute workloads. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput. |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication (successor to SSL). |
| **REST** | Representational State Transfer — an architectural style

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:10 AM EST.*
