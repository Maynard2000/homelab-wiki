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

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:------|:---------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds) |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `ram_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc` |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) for Grafana annotations and AI time-window labeling |

`node_inventory` is upserted on boot and every 6 hours. `node_events` are emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin.

### Telemetry Payload Builder

The `telemetry_payload.py` script in `lab-runner` assembles topology-aware payloads. It merges:

- **`INV_JSON`** — node inventory from topology collection
- **`THRESH_JSON`** (`telemetry_cfg/thresholds.json`) — scoring thresholds per metric
- **`META_JSON`** (`telemetry_cfg/node_metadata.json`) — role badges, purpose, expected services
- **`profile_infra.yaml`** (`~/homelab-iac/`) — live service definitions merged into node metadata

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto the static metadata, ensuring expected-services lists stay current with declared infrastructure state. `build_topology_json()` produces the full node-health payload, optionally including live utilization probes via `collect_live_util`.

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | All enrolled nodes + inventory JSON |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series rows (all nodes) |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change annotation |

## Deployment & Wiring

### Ports & Services

| Host | Service | Port |
|:-----|:--------|:-----|
| `infra-pi-01` (`192.168.1.110`) | telemetry-server | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `:3000` |
| Caddy (`192.168.1.2`) | Reverse proxy | `:443` |

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`):** The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence:** Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry state survives diskless node reboots.

### Data Flow Summary

1. Agent samples at 2s → averages over 30s → `POST /api/ingest` to `:8091`
2. Collector writes to SQLite WAL database
3. Grafana reads SQLite directly (read-only) via `frser-sqlite-datasource`
4. Caddy terminates TLS at `maynard-homelab.dev` and proxies to Grafana
5. Raphael and Ansible callbacks emit events via `POST /api/events` for annotation correlation

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — standardized hardware identification data (SMBIOS) |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here for stability |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless nodes |
| **LBU** | Alpine Linux's `lbu` (lbu = local backup utility) — manages diskless overlay persistence |
| **VRAM** | Video RAM — memory dedicated to GPU framebuffers and compute workloads |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric |
| **TLS** | Transport Layer Security — cryptographic protocol for HTTPS encryption |
| **SMBIOS** | System Management BIOS — table of hardware info exposed by firmware |
| **GPU** | Graphics Processing Unit — parallel compute hardware used for AI/graphics |
| **NIC** | Network Interface Controller — physical or virtual network adapter |
| **CPU** | Central Processing Unit — primary compute processor |
| **HTTP** | HyperText Transfer Protocol — application-layer protocol for client-server communication |
| **SQLite** | Embedded relational database engine storing data in a single file |
| **Grafana** | Open-source dashboarding platform for time-series visualization |
| **Caddy** | Web server acting as reverse proxy with automatic TLS |
| **Ansible** | Agentless automation tool for infrastructure configuration management |
| **Raphael** | The AI assistant that orchestrates homelab workflows and emits telemetry events |

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:40 PM EST.*
