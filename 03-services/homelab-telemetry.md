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

The server listens on port `8091` and exposes a REST API under `/telemetry-api/*`:

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series across nodes |
| `POST` | `/api/inventory` | Upsert static hardware specs |
| `POST` | `/api/ingest` | Insert 30s averaged metric |
| `POST` | `/api/events` | Record activity annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` contains three core tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Payload Construction (`telemetry_payload.py`)

The `telemetry_payload.py` module in `lab-runner` assembles topology-aware telemetry payloads. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `~/homelab-iac/profile_infra.yaml`, scoring metrics against thresholds in `telemetry_cfg/thresholds.json`. The `_merged_meta()` function enriches each node entry with `role_badge`, `purpose`, and `expected_services` derived from the Ansible profile.

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive.

## Deployment & Wiring

### Ports & Services

| Hostname (`IP`) | Service | Port |
|-----------------|---------|------|
| `infra-pi-01` (`192.168.1.110`) | telemetry-server | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `:3000` |
| Caddy proxy (`192.168.1.2`) | Reverse proxy | `:443` |

### Data Flow

1. Agents POST to `http://infra-pi-01:8091/api/ingest` every 30 seconds.
2. Inventory upserts hit `/api/inventory` on boot and every 6-hour cycle.
3. Raphael and Ansible callbacks write annotations via `/api/events`.
4. Grafana queries `telemetry.db` directly (read-only) using the `frser-sqlite-datasource` plugin.
5. Caddy terminates TLS at `192.168.1.2` and proxies to Grafana on `:3000`.

### Persistence on Diskless Nodes

For Alpine-based diskless Pis, the telemetry agent and its configuration live under `/opt/homelab-telemetry`. Changes are committed to the Alpine local backup overlay with `lbu` and packaged into the PXE netboot image so they survive reboots.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, preventing lock contention. |
| **DMI** | Desktop Management Interface — a standard for reporting hardware information (manufacturer, serial, BIOS) exposed by the system firmware. |
| **UAS** | USB Attached SCSI — a protocol that enables command queuing over USB for faster storage, but can cause instability on certain bridge chips. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard; VL805 is a common VL805-family chip on Raspberry Pi boards. |
| **PXE** | Preboot Execution Environment — a protocol for booting a machine over the network without a local disk. |
| **lbu** | Local Backup Utility — Alpine Linux's tool for persisting changes to a diskless system's configuration into an overlay archive. |
| **VRAM** | Video RAM — memory dedicated to GPU framebuffers and compute workloads. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput expressed as the number of read/write operations completed per second. |
| **TLS** | Transport Layer Security — the cryptographic protocol (successor to SSL) that encrypts HTTP traffic, terminated here by Caddy. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where retrieved documents supplement a language model's context; relevant to how telemetry data feeds AI right-sizing decisions. |
| **Hub-and-spoke** | A network topology where all agents (spokes) communicate

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:44 AM EST.*
