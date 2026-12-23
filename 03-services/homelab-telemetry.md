# homelab-telemetry

## Purpose & Architecture

The `homelab-telemetry` project is a lightweight, zero-dependency telemetry pipeline built for workload correlation and AI right-sizing across a mixed fleet of x86 Ubuntu nodes, NVIDIA Jetson boards, and diskless Alpine Raspberry Pis. It collects hardware metrics, stores them in a SQLite WAL-mode database, and surfaces them through Grafana dashboards accessible at `https://maynard-homelab.dev`.

### Architecture Overview

The system follows a three-tier hub-and-spoke model:

1. **[Telemetry](/glossary#telemetry) Agents** run on every cluster node as a Python stdlib-only service. They sample system metrics at 2-second intervals and emit 30-second rolling averages via HTTP POST to the central collector.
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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals. Every 30 seconds it computes a rolling average and POSTs the result to the collector at `/api/ingest`.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:--|:--|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling. |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:--|:--|:--|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + latest hardware inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch hardware inventory for a single node |
| `GET` | `/api/series?mins=60` | Query recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory for a node |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity or state-change annotation span |

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The `build_topology_json()` function in `lab-runner/telemetry_payload.py` assembles a live topology view by merging:

- **`INV_JSON`** — node inventory from the topology module.
- **`thresholds.json`** (`telemetry_cfg/thresholds.json`) — per-metric scoring thresholds.
- **`node_metadata.json`** (`telemetry_cfg/node_metadata.json`) — role badges, purpose strings, and expected services per host.
- **`profile_infra.yaml`** (`~/homelab-iac/profile_infra.yaml`) — infrastructure profile that augments node metadata with defined services from the Ansible inventory.

The `_merged_meta()` helper overlays `profile_infra.yaml` service definitions onto `node_metadata.json`, ensuring expected-services lists stay in sync with the IaC source of truth.

## Deployment & Wiring

### Ports & Endpoints

| Host | Port | Service |
|:--|:--|:--|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboards |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → `maynard-homelab.dev` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE-booted Alpine image, ensuring the telemetry agent survives reboots on diskless Pis.

### Data Flow Summary

1. Agents sample at 2s, average over 30s, POST to `:8091/api/ingest`.
2. Inventory upserts hit `:8091/api/inventory` on boot and every 6 hours.
3. Raphael and Ansible callbacks write event annotations via `:8091/api/events`.
4. Grafana reads `telemetry.db` directly (read-only) and renders dashboards.
5. Caddy terminates TLS at `maynard-homelab.dev` and proxies to Grafana.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:--|:--|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, preventing lock contention. |
| **DMI** | Desktop Management Interface — firmware data (motherboard, BIOS, memory slots) exposed by the system, read via `dmidecode`. |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain USB-to-SATA bridges; disabled here via kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3.x host controller standard. |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless Alpine Pis. |
| **LBU** | Alpine's `lbu` (lbu-commit/lbu-package) tool for persisting changes to the diskless overlay into the boot image. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative code (here, Ansible playbooks and YAML profiles). |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three or more initial letters (e.g., CPU, RAM, DMI). |
| **Rolling Average** | A statistical mean computed over a sliding time window (here, 30 seconds of 2-second samples) to smooth out spikes. |
| **VRAM** | Video RAM — dedicated memory on a GPU, monitored for AI workload right-sizing. |
| **Hub-and

---
*Curated by Raphael from Git + RAG on 2026-12-23 03:58 PM EST.*
