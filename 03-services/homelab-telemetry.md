# homelab-telemetry

## Purpose & Architecture

The `homelab-telemetry` project is a lightweight, zero-dependency telemetry pipeline built for workload correlation and AI right-sizing across a mixed fleet of x86 Ubuntu nodes, NVIDIA Jetson boards, and diskless Alpine Raspberry Pis. It collects hardware metrics, stores them in a SQLite WAL-mode database, and surfaces them through Grafana dashboards accessible at `https://maynard-homelab.dev`.

### Architecture Overview

The system follows a three-tier hub-and-spoke model:

1. **Telemetry Agents** run on every cluster node as a Python [stdlib-only](/glossary#stdlib-only) service. They sample system metrics at 2-second intervals and emit 30-second rolling averages via HTTP POST to the central collector.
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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals, then emits a 30-second rolling average via HTTP POST to the collector's `/api/ingest` endpoint.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:------|:---------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds); upserted on boot and every 6 hours |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc` |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + latest hardware inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch hardware inventory for a single node |
| `GET` | `/api/series?mins=60` | Query recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory for a node |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity or state-change annotation span |

### Topology & Metadata Integration

The `lab-runner` telemetry payload module (`telemetry_payload.py`) merges node metadata from two sources:

- **`telemetry_cfg/node_metadata.json`** — static per-node metadata (role badge, purpose, expected services).
- **`homelab-iac/profile_infra.yaml`** — live service definitions from the Ansible inventory, merged at runtime so `expected_services` stays current without manual edits.

The `build_topology_json()` function reads the Ansible inventory (`INV_JSON`), loads alerting thresholds from `telemetry_cfg/thresholds.json`, scores each metric via `eval_thresholds`, and computes per-node health. When `live=True`, it calls `collect_telemetry()` for real-time data and `collect_live_util()` for current utilization probes.

## Deployment & Wiring

### Ports & Services

| Hostname (`IP`) | Service | Port |
|:----------------|:--------|:-----|
| `infra-pi-01` (`192.168.1.110`) | Telemetry collector API | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana dashboards | `:3000` |
| Caddy proxy (`192.168.1.2`) | TLS termination / reverse proxy | `:443` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives power cycles on diskless nodes.

### Data Flow Summary

1. Agents POST to `:8091/api/ingest` every 30 seconds.
2. The collector writes to SQLite in [WAL](/glossary#wal) mode for concurrent read performance.
3. Grafana reads the database directly (read-only) via the `frser-sqlite-datasource` plugin.
4. Caddy terminates TLS at `maynard-homelab.dev` and proxies to Grafana on `:3000`.
5. Raphael and Ansible callbacks POST to `/api/events` to annotate timelines for AI-driven right-sizing decisions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without locking conflicts |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here to avoid xHCI resets |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless node provisioning |
| **LBU** | Alpine Linux's `lbu` (lbu-commit/lbu-package) tool for persisting changes to the diskless overlay |
| **VRAM** | Video RAM — dedicated memory on a GPU |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication (successor to SSL) |
| **stdlib-only** | A Python program using only the standard library with no third-party pip dependencies |
| **hub-and-spoke** | A topology where all agents (spokes) report to a central server (hub) |
| **right-sizing** | Matching workload resource allocation to actual demand, avoiding over-provisioning |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:22 AM EST.*
