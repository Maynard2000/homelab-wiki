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

Each node runs a lightweight Python agent that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second windows before being POSTed to the collector at `:8091`.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:------|:---------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling. |

### Collector API (`:8091` / `/telemetry-api/*`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + latest hardware inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch hardware inventory for a single node |
| `GET` | `/api/series?mins=60` | Query recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory for a node |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity or state-change annotation span |

### Payload Builder (`lab-runner/telemetry_payload.py`)

The `telemetry_payload.py` module in `lab-runner` orchestrates topology-aware telemetry assembly. It merges node metadata from two sources:

- **`telemetry_cfg/node_metadata.json`** — base metadata including `role_badge`, `purpose`, and `expected_services`.
- **`~/homelab-iac/profile_infra.yaml`** — infrastructure profile that augments `expected_services` by parsing defined systemd units from each node's service declarations.

The `build_topology_json(live=True)` function reads the Ansible inventory (`INV_JSON`), loads alerting thresholds from `telemetry_cfg/thresholds.json`, and calls `collect_telemetry()` to produce a full topology snapshot with live metrics, health scores, and hardware profiles.

### Hardware & Netboot Operational Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

## Deployment & Wiring

### Ports

| Service | Port | Role |
|:--------|:-----|:-----|
| Telemetry Server | `8091` | Ingest + API on `infra-pi-01` |
| Grafana | `3000` | Dashboard (read-only SQLite) |
| Caddy | `443` | TLS termination, reverse proxy |

### Key Paths

| Path | Purpose |
|:-----|:--------|
| `/mnt/telemetry-data/telemetry.db` | SQLite WAL-mode database |
| `/opt/homelab-telemetry` | Agent/server install on diskless nodes |
| `~/homelab-iac/profile_infra.yaml` | Node service definitions for metadata merge |
| `telemetry_cfg/thresholds.json` | Alerting thresholds for health scoring |
| `telemetry_cfg/node_metadata.json` | Base node role/purpose metadata |

### Integration Points

- **Raphael workflows** POST to `/api/events` to annotate deployment windows and state changes.
- **`homelab-iac` Ansible callback plugin** emits events for playbook runs, enabling Grafana annotation overlays.
- **`lab-runner`** consumes `/api/nodes/<id>` for hardware spec refresh (`REFRESH SPECS`) and builds topology JSON for AI right-sizing decisions.
- **Caddy** at `192.168.1.2` proxies `https://maynard-homelab.dev` to Grafana on `:3000`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without locking the entire database. |
| **DMI** | Desktop Management Interface — standardized data about hardware (motherboard, BIOS, memory slots) exposed by the firmware. |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain USB-to-SATA bridges; disabled via kernel quirk here. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3.x host controller standard. |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless Alpine nodes. |
| **LBU** | Alpine's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless Alpine Linux installations. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation like "RAM" or "CPU". |
| **GPU** | Graphics Processing Unit — specialized processor for parallel compute (also used for AI workloads here). |
| **VRAM** | Video RAM — memory dedicated to the GPU. |
| **NIC** | Network Interface Controller — physical or virtual network adapter. |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:02 PM EST.*
