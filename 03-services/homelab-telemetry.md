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

The server listens on port `8091` and exposes a REST API under `/telemetry-api/*`:

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes |
| `GET` | `/api/nodes/<id>` | Hardware inventory for one node |
| `GET` | `/api/series?mins=60` | Recent time-series across nodes |
| `POST` | `/api/inventory` | Upsert static hardware specs |
| `POST` | `/api/ingest` | Insert 30s averaged metric |
| `POST` | `/api/events` | Record activity annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses three tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI, CPU topology, RAM slots, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages including `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, and `top_mem_proc`.
- **`node_events`** — Activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Payload Assembly (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` orchestrates topology-aware payload construction. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, enriching each node entry with `role_badge`, `purpose`, and `expected_services`. It pulls live telemetry via `collect_telemetry()`, scores metrics against thresholds in `telemetry_cfg/thresholds.json`, and computes node health scores.

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot image.

## Deployment & Wiring

### Ports & Services

| Host | Service | Port |
|------|---------|------|
| `infra-pi-01` (`192.168.1.110`) | Telemetry Server | `8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `3000` |
| `caddy-proxy` (`192.168.1.2`) | Caddy Reverse Proxy | `443` |

### Key Paths

| Path | Purpose |
|------|---------|
| `/mnt/telemetry-data/telemetry.db` | SQLite WAL database |
| `/opt/homelab-telemetry` | Agent & server code |
| `/opt/infra/pxe/cmdline.txt` | PXE kernel cmdline (quirks) |
| `~/homelab-iac/profile_infra.yaml` | Node service definitions |
| `telemetry_cfg/thresholds.json` | Metric scoring thresholds |
| `telemetry_cfg/node_metadata.json` | Node role/purpose metadata |

### Data Flow

1. Agents POST to `http://infra-pi-01:8091/api/ingest` every 30 seconds.
2. Raphael and Ansible POST annotations to `/api/events` for workflow correlation.
3. Grafana queries `telemetry.db` directly via the `frser-sqlite-datasource` plugin.
4. Caddy at `192.168.1.2` terminates TLS for `https://maynard-homelab.dev` and proxies to Grafana `:3000`.

### Integration with homelab-iac

The `homelab-iac` Ansible callback plugin emits `node_events` rows, enabling Grafana annotation overlays that correlate deployments with performance changes. The `profile_infra.yaml` file defines expected services per node, which `telemetry_payload.py` merges into topology JSON for health scoring and dashboard display.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — standardized hardware identification data |
| **UAS** | USB Attached SCSI — a protocol that can cause resets on certain bridge chips |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol |
| **LBU** | Alpine Linux's `lbu` (lbu = local backup utility) for persisting overlay changes |
| **TLS** | Transport Layer Security — cryptographic protocol for HTTPS encryption |
| **VRAM** | Video RAM — memory on a GPU |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric |
| **RAG** | Retrieval-Augmented Generation — pattern combining search with LLM generation |
| **TLA** | Three-Letter Acronym — shorthand abbreviation like "CPU" or "RAM" |
| **Hub-and-spoke** | Architecture where all nodes report to

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:17 AM EST.*
