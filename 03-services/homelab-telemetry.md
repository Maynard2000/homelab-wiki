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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second rolling windows before being POSTed to the collector at `:8091/api/ingest`.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Purpose |
|:------|:--------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, NIC speeds); upserted on boot and every 6 hours |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `ram_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc` |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) for Grafana annotations and AI time-window labeling |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + latest inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch hardware inventory for one node |
| `GET` | `/api/series?mins=60` | Query recent time-series metric rows |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert a 30s averaged metric sample |
| `POST` | `/api/events` | Record an activity/state-change annotation |

### Payload Builder (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` orchestrates topology-aware telemetry payloads. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, scoring metrics against thresholds in `telemetry_cfg/thresholds.json`. Key functions:

- **`_merged_meta()`** — combines static JSON metadata with live Ansible-defined services from `profile_infra.yaml`, ensuring `expected_services` stays current.
- **`build_topology_json(live)`** — reads the Ansible inventory (`INV_JSON`), loads thresholds, and optionally calls `collect_telemetry()` for live probes. Returns a full topology snapshot used by Raphael for right-sizing decisions.

Supporting modules include `topology.py` (inventory + telemetry collection), `eval_thresholds.py` (metric scoring and node health computation), `hw_profile_loader.py` (hardware spec loading), and `live_util_probe.py` (live utilization sampling).

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|:-----|:-----|:--------|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboards |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → `maynard-homelab.dev` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

### Data Flow

1. Agents POST to `/api/ingest` every 30 seconds with averaged metrics.
2. Raphael and the `homelab-iac` Ansible callback plugin POST to `/api/events` for workflow annotations.
3. Grafana reads `telemetry.db` directly (read-only) via the `frser-sqlite-datasource` plugin.
4. Caddy terminates TLS at `192.168.1.2` and proxies to Grafana on `:3000`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads while a write is in progress, critical for a collector receiving frequent POSTs while Grafana queries simultaneously. |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI, used to populate `node_inventory` with chassis, board, and memory slot details. |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here via kernel quirk because the ASMedia bridge causes xHCI resets under sustained write load. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard; resets on this controller were the symptom that prompted the UAS quirk. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless Alpine Pis to load their root filesystem and telemetry overlay at boot. |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless Alpine systems, packaging config and custom software into the boot archive. |
| **VRAM** | Video RAM — dedicated GPU memory; tracked as a percentage to monitor AI workload memory pressure on Jetson and discrete GPU nodes. |
| **Raphael** | The AI assistant/orchestrator that consumes telemetry via the collector API for workload correlation, right-sizing, and event annotation. |
| **Ansible callback plugin** | A plugin in `homelab-iac` that emits events to the telemetry collector during playbook runs, enabling Grafana annotations tied to infrastructure changes. |
| **Rolling

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:02 AM EST.*
