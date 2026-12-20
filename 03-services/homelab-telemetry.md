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
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series metrics |
| `POST` | `/api/inventory` | Upsert static hardware specs |
| `POST` | `/api/ingest` | Insert 30s averaged metric |
| `POST` | `/api/events` | Record activity annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses WAL mode and contains three core tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages including `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, and `top_mem_proc`.
- **`node_events`** — Lightweight activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Telemetry Payload Builder

The `telemetry_payload.py` module in `lab-runner` orchestrates topology-aware payload construction. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, producing enriched topology JSON. Key inputs include:

- `telemetry_cfg/thresholds.json` — scoring thresholds for health evaluation
- `telemetry_cfg/node_metadata.json` — role badges, purpose strings, expected services
- `homelab-iac/profile_infra.yaml` — authoritative node/service definitions merged at runtime

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto the static metadata, ensuring expected-services lists stay in sync with the IaC source of truth.

## Deployment & Wiring

### Ports & Network

| Host | Port | Service |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | `8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `3000` | Grafana dashboards |
| Caddy (`192.168.1.2`) | `443` | TLS reverse proxy |

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`):** The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence:** Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE-booted Alpine image, ensuring telemetry survives diskless reboots.

### Grafana Integration

Grafana reads the SQLite database directly using the `frser-sqlite-datasource` plugin (no intermediate data source needed). The Caddy reverse proxy at `192.168.1.2` terminates TLS for `https://maynard-homelab.dev` and forwards dashboard traffic to Grafana on `:3000`.

### Ansible & Raphael Integration

The `homelab-iac` Ansible callback plugin emits events to `/api/events`, enabling Grafana annotation overlays that correlate deployment activity with metric spikes. Raphael queries `/api/nodes/<id>` during `REFRESH SPECS` workflows to pull live hardware inventory for AI right-sizing decisions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — standardized hardware identification data |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain bridge chips |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x controller standard |
| **PXE** | Preboot Execution Environment — network booting without a local disk |
| **LBU** | Alpine's `lbu` (lbu = "local backup utility") — manages diskless overlay persistence |
| **IaC** | Infrastructure as Code — declarative infrastructure managed via tools like Ansible |
| **TLS** | Transport Layer Security — cryptographic protocol for HTTPS encryption |
| **VRAM** | Video RAM — dedicated memory on a GPU |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric |
| **NIC** | Network Interface Controller — hardware network adapter |
| **TLA** | Three-Letter Acronym — shorthand abbreviation (e.g., CPU, RAM) |
| **Rolling Average** | A metric computed over a sliding time window (here, 30 seconds) |
| **Hub-and-Spoke** | Architecture where all nodes report to a central server (hub) |
| **Stdlib-only** | Using only Python's standard library — no third-party pip packages |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:27 PM EST.*
