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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals. Every 30 seconds it computes rolling averages and POSTs them to the collector at `/api/ingest`.

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses three tables:

| Table | Purpose |
|:------|:--------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, NIC speeds) |
| `node_metrics` | 30s rolling averages (`cpu_pct`, `gpu_pct`, `temp_c`, etc.) |
| `node_events` | Activity/state-change markers for Grafana annotations |

`node_inventory` is upserted on boot and every 6 hours. `node_metrics` captures `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, and `top_mem_proc`.

### Collector API (`:8091`)

| Method | Path | Purpose |
|:------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/series?mins=60` | Recent time-series across nodes |
| `POST` | `/api/inventory` | Upsert hardware inventory |
| `POST` | `/api/ingest` | Insert averaged metric sample |
| `POST` | `/api/events` | Record annotation span |

### Telemetry Payload Builder

The `telemetry_payload.py` module in `lab-runner` assembles topology-aware payloads. It merges static metadata from `telemetry_cfg/node_metadata.json` with live service definitions from `homelab-iac/profile_infra.yaml`, producing a unified node view with `role_badge`, `purpose`, and `expected_services`. It also integrates with `eval_thresholds` for health scoring and `hw_profile_loader` for hardware spec context.

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`):** The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence:** Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot image, ensuring telemetry survives diskless reboots.

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|:--------|:-----|:---------|
| Telemetry Server | `8091` | HTTP (internal) |
| Grafana | `3000` | HTTP (proxied) |
| Caddy | `443` | HTTPS (external) |

### Data Flow

1. Agents POST to `infra-pi-01:8091/api/ingest` every 30 seconds.
2. Raphael and Ansible workflows POST to `/api/events` for annotation spans.
3. Grafana reads `telemetry.db` directly (read-only) via the SQLite datasource plugin.
4. Caddy at `192.168.1.2` terminates TLS and proxies `maynard-homelab.dev` to Grafana.

### Configuration Files

| File | Role |
|:-----|:-----|
| `telemetry_cfg/thresholds.json` | Alert thresholds for health scoring |
| `telemetry_cfg/node_metadata.json` | Static node roles and purposes |
| `homelab-iac/profile_infra.yaml` | Live service definitions per node |

### Deployment via Ansible

The `homelab-iac` repository manages deployment through playbooks. The Ansible callback plugin emits events to `/api/events` during runs, creating Grafana annotation spans that correlate infrastructure changes with metric anomalies. The `profile_infra.yaml` file serves as the single source of truth for expected services, which the telemetry payload builder merges into node metadata for dashboard display.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — hardware identification data from firmware |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain USB-SATA bridges |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless nodes |
| **LBU** | Alpine Linux's `lbu` (lbu-commit/lbu-package) tool for persisting overlay changes |
| **VRAM** | Video RAM — dedicated memory on a GPU |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS connections |
| **RAG** | Retrieval-Augmented Generation — pattern combining retrieval with LLM generation |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like CPU, RAM, NIC |
| **Hub-and-spoke** | Architecture where all nodes report to a central collector (hub) |
| **Rolling average** | A metric computed over a sliding time window to smooth spikes |
| **Annotation span** | A time-bounded event marker used to correlate changes with metrics |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:35 PM EST.*
