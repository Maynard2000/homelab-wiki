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

### Telemetry Payload Builder

The `telemetry_payload.py` script in `lab-runner` orchestrates topology-aware payload construction. It merges data from multiple sources:

- **`telemetry_cfg/thresholds.json`** — scoring thresholds for metric evaluation
- **`telemetry_cfg/node_metadata.json`** — per-node role badges, purpose descriptions, and expected services
- **`homelab-iac/profile_infra.yaml`** — infrastructure profile that augments node metadata with defined services from Ansible inventory
- **`INV_JSON`** — cluster inventory for node enumeration

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto the static node metadata, ensuring expected-services lists stay in sync with declared infrastructure. The `build_topology_json()` function assembles a full topology snapshot, optionally collecting live telemetry via `collect_live_util` and `collect_telemetry`.

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses three tables:

| Table | Purpose | Key Columns |
|:------|:--------|:------------|
| `node_inventory` | Static hardware specs | DMI/device-tree, CPU topology, RAM slots, NIC speeds |
| `node_metrics` | 30s rolling averages | `cpu_pct`, `ram_pct`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c` |
| `node_events` | Activity/state markers | `ts`, `end_ts`, `event_type`, `label`, `meta_json` |

`node_inventory` is upserted on boot and every 6 hours. `node_events` are emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/series?mins=60` | Recent time-series rows |
| `POST` | `/api/inventory` | Upsert hardware inventory |
| `POST` | `/api/ingest` | Insert metric sample |
| `POST` | `/api/events` | Record annotation span |

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|:-----|:-----|:--------|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboards |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → Grafana |

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`):** The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence:** Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry agent code survives reboots on diskless nodes.

### Data Flow Summary

1. Agent samples at 2s → averages over 30s → `POST /api/ingest` to `:8091`
2. Collector writes to SQLite WAL-mode DB
3. Grafana reads SQLite directly via `frser-sqlite-datasource`
4. Caddy proxies `https://maynard-homelab.dev` → Grafana `:3000`
5. Raphael and Ansible callbacks write events via `POST /api/events` for annotation correlation

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, preventing lock contention. |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI (manufacturer, serial, RAM slots). |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain USB-to-SATA bridges; disabled here via kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard; VL805 is a common Raspberry Pi 4/5 chip. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless nodes to load their OS image. |
| **LBU** | Alpine Linux's `lbu` (lbu = local backup utility) — manages the persistent overlay on diskless Alpine systems. |
| **VRAM** | Video RAM — dedicated memory on a GPU; tracked here for AI workload right-sizing decisions. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput used to characterize disk performance. |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like CPU, RAM, NIC used throughout infrastructure documentation. |
| **Hub-and-Spoke** | A topology where all agents (spokes) report to a central server (hub), simplifying collection and reducing mesh complexity. |
| **Rolling Average** | A statistical window that smooths instantaneous samples over time (here, 30 seconds) to reduce noise in dashboards. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:31 AM EST.*
