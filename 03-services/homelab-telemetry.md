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

The server on `infra-pi-01` listens on port `8091` and exposes a REST-style API:

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/series?mins=60` | Recent time-series across nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses WAL mode and contains three core tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages including `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Lightweight activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Payload Construction (`telemetry_payload.py`)

The `lab-runner/telemetry_payload.py` module orchestrates topology-aware telemetry payloads. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, producing a unified view of each node's role badge, purpose, and expected services. Key modules it imports:

- `topology` — reads `INV_JSON` and calls `collect_telemetry()`
- `eval_thresholds` — loads `thresholds.json`, scores metrics, computes node health
- `hw_profile_loader` — loads hardware spec profiles
- `live_util_probe` — collects live utilization data

The `_merged_meta()` function walks `profile_infra.yaml` nodes, extracts defined services, and appends them to each node's `expected_services` list, ensuring Grafana dashboards and health scoring reflect actual deployed workloads.

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`):** The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence:** Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot artifacts, ensuring telemetry survives diskless reboots.

## Deployment & Wiring

### Ports & Services

| Host | Service | Port |
|------|---------|------|
| `infra-pi-01` (`192.168.1.110`) | Telemetry Server | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `:3000` |
| `caddy-proxy` (`192.168.1.2`) | Reverse Proxy | `:443` |

### Data Flow

1. Agents on all cluster nodes POST to `http://192.168.1.110:8091/api/ingest` every 30 seconds.
2. Raphael and Ansible workflows POST to `/api/events` for annotation spans.
3. Grafana queries `telemetry.db` directly (read-only) via the `frser-sqlite-datasource` plugin.
4. Caddy at `192.168.1.2` terminates TLS for `https://maynard-homelab.dev` and proxies to Grafana `:3000`.

### Configuration Files

| File | Role |
|------|------|
| `telemetry_cfg/thresholds.json` | Metric scoring thresholds |
| `telemetry_cfg/node_metadata.json` | Per-node role/purpose metadata |
| `profile_infra.yaml` | IaC node/service definitions |
| `/opt/infra/pxe/cmdline.txt` | USB quirk for mSATA stability |

### Persistence on Diskless Nodes

On Alpine diskless Pis, the telemetry agent and its configuration live under `/opt/homelab-telemetry`. Changes are committed to the Alpine local backup store with `lbu` and packaged into PXE boot artifacts so they persist across reboots without a writable root filesystem.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without locking the entire database. |
| **DMI** | Desktop Management Interface — standardized hardware identification data (manufacturer, serial, board info) exposed by the BIOS/UEFI. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here via quirk to avoid xHCI resets on the ASMedia bridge. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard; VL805 is a common Raspberry Pi variant. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless nodes to load their OS image. |
| **lbu

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:41 PM EST.*
