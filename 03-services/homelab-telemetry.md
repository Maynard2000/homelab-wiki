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
|:--|:--|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling. |

### Collector API (`:8091` / `/telemetry-api/*`)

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

The `telemetry_payload.py` script in `lab-runner` orchestrates topology-aware telemetry assembly. It imports from several sibling modules:

- **`topology.py`** — provides `INV_JSON` (inventory JSON path) and `collect_telemetry()` for live metric gathering.
- **`eval_thresholds.py`** — supplies `load_json`, `score_metric`, and `compute_node_health` for threshold-based evaluation.
- **`hw_profile_loader.py`** — `load_hw_specs` loads hardware profile definitions.
- **`live_util_probe.py`** — `collect_live_util` gathers live utilization probes.

Configuration files live under `telemetry_cfg/`:

- **`thresholds.json`** — metric scoring thresholds.
- **`node_metadata.json`** — per-node metadata (role badge, purpose, expected services).

The script also merges node metadata from `~/homelab-iac/profile_infra.yaml`, pulling in defined services per host so that `expected_services` stays in sync with the IaC source of truth. The `build_topology_json(live=True)` function assembles a full topology snapshot combining inventory, thresholds, merged metadata, and live telemetry.

## Deployment & Wiring

### Ports & Endpoints

| Host | Port | Service |
|:--|:--|:--|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboard |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → `maynard-homelab.dev` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot image, ensuring telemetry survives diskless reboots.

### Data Flow Summary

1. Agents POST 30-second averaged metrics to `POST /api/ingest` on `infra-pi-01:8091`.
2. Raphael workflows and the Ansible callback plugin emit annotations via `POST /api/events`.
3. Hardware inventory is upserted on boot and every 6 hours via `POST /api/inventory`.
4. Grafana reads `telemetry.db` directly through the `frser-sqlite-datasource` plugin.
5. Caddy terminates TLS at `192.168.1.2` and proxies `https://maynard-homelab.dev` to Grafana.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:--|:--|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, improving performance for read-heavy workloads. |
| **DMI** | Desktop Management Interface — a standard for reporting hardware information (BIOS, CPU, RAM slots) from the motherboard. |
| **UAS** | USB Attached SCSI — a protocol that can improve USB storage performance but is known to cause resets on certain bridge chips; disabled here via a kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard; the VL805 is a common chip that can reset under heavy write load without the quirk. |
| **PXE** | Preboot Execution Environment — a protocol for booting a machine over the network without a local disk, used here for diskless Alpine Pis. |
| **LBU** | Alpine Linux's `lbu` (lbu = "lbu backup utility") manages the diskless overlay, persisting changes into the

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:41 AM EST.*
