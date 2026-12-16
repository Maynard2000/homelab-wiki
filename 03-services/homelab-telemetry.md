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
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, NIC speeds); upserted on boot + every 6h |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `ram_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc` |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) for Grafana annotations and AI time-window labeling |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + latest inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Single-node hardware inventory (Raphael `REFRESH SPECS`) |
| `GET` | `/api/series?mins=60` | Recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert a 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change annotation span |

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The `telemetry_payload.py` module orchestrates topology-aware telemetry assembly. It merges node metadata from two sources:

- **`telemetry_cfg/node_metadata.json`** — static role badges, purpose strings, and expected services.
- **`~/homelab-iac/profile_infra.yaml`** — live Ansible-defined services per node, merged at runtime via `_merged_meta()`.

Key functions:

- `build_topology_json(live=False)` — reads the Ansible inventory (`INV_JSON`), loads thresholds from `telemetry_cfg/thresholds.json`, merges metadata, and optionally calls `collect_telemetry()` for live probes.
- `collect_live_util` — gathers real-time utilization data.
- `score_metric` / `compute_node_health` — evaluates metrics against thresholds to produce health scores.
- `load_hw_specs` (via `hw_profile_loader`) — loads hardware profile specifications for right-sizing context.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|:-----|:-----|:--------|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana (read-only SQLite) |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → `maynard-homelab.dev` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

### Configuration Files

| Path | Role |
|:-----|:-----|
| `telemetry_cfg/thresholds.json` | Alert/scoring thresholds per metric |
| `telemetry_cfg/node_metadata.json` | Static node roles, purposes, expected services |
| `~/homelab-iac/profile_infra.yaml` | Live Ansible node/service definitions (merged at runtime) |
| `/opt/infra/pxe/cmdline.txt` | Kernel boot args (USB quirks for `infra-pi-01`) |

### Data Flow Summary

1. Agent samples at 2s → averages over 30s → `POST /api/ingest` to `:8091`.
2. Collector writes to `node_metrics` in SQLite WAL mode.
3. Raphael workflows and the `homelab-iac` Ansible callback plugin emit `POST /api/events` for annotation spans.
4. Grafana queries SQLite directly via `frser-sqlite-datasource`; Caddy terminates TLS at `maynard-homelab.dev`.
5. `telemetry_payload.py` pulls topology + live telemetry for AI right-sizing and health scoring workflows.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes without locking |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here to avoid xHCI resets |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless node provisioning |
| **LBU** | Alpine's `lbu` (lbu-overlay) tool for committing changes to the diskless overlay and packaging them for netboot |
| **VRAM** | Video RAM — dedicated memory on a GPU |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication (HTTPS) |
| **Hub-and

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:01 AM EST.*
