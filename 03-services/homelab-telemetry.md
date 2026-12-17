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
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds). Upserted on boot and every 6 hours. |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`. |
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling. |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | All enrolled nodes + latest hardware inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Single-node hardware inventory (Raphael `REFRESH SPECS`) |
| `GET` | `/api/series?mins=60` | Recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory for a node |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity or state-change annotation span |

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The payload builder merges data from multiple sources:

- **`telemetry_cfg/thresholds.json`** — metric thresholds for health scoring.
- **`telemetry_cfg/node_metadata.json`** — per-node role badges, purpose, and expected services.
- **`homelab-iac/profile_infra.yaml`** — infrastructure profile that augments node metadata with defined services from the Ansible inventory.
- **`topology.py`** — provides `INV_JSON` (node inventory) and `collect_telemetry()` for live metric collection.
- **`eval_thresholds.py`** — loads thresholds, scores individual metrics, and computes overall node health.
- **`hw_profile_loader.py`** — loads hardware specification profiles.
- **`live_util_probe.py`** — collects live utilization data.

The `_merged_meta()` function overlays `profile_infra.yaml` service definitions onto `node_metadata.json`, ensuring expected-services lists stay in sync with Ansible-defined units.

## Deployment & Wiring

### Ports & Services

| Host | Service | Port |
|:-----|:--------|:-----|
| `infra-pi-01` (`192.168.1.110`) | Telemetry collector API | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `:3000` |
| `192.168.1.2` | Caddy reverse proxy | `:443` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot artifact, ensuring telemetry survives diskless reboots.

### Integration Points

- **Raphael workflows** emit events via `POST /api/events` for annotation spans.
- **`homelab-iac` Ansible callback plugin** records state-change events automatically during playbook runs.
- **Grafana** reads `node_metrics` and `node_events` directly from SQLite (read-only) for dashboard panels and annotation overlays.
- **Caddy** at `192.168.1.2` terminates TLS for `https://maynard-homelab.dev` and proxies to Grafana on `:3000`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without blocking. |
| **DMI** | Desktop Management Interface — standardized hardware identification data (motherboard, BIOS, memory slots) exposed by the firmware. |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain USB-to-SATA bridges; disabled here via kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard; VL805 is a common Raspberry Pi USB controller chip. |
| **PXE** | Preboot Execution Environment — network booting protocol used by diskless nodes to load their OS image. |
| **LBU** | Alpine Linux's `lbu` (lbu = local backup utility) — manages the persistent overlay on diskless Alpine systems. |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like CPU, RAM, NIC. |
| **NIC** | Network Interface Controller — hardware providing network connectivity (Ethernet/Wi-Fi). |
| **VRAM** | Video RAM — memory dedicated to GPU workloads. |
| **GPU** | Graphics Processing Unit — specialized processor for parallel compute and graphics rendering. |
| **CPU** | Central Processing Unit — the primary processor executing general-purpose instructions. |
| **RAM** | Random Access Memory

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:03 PM EST.*
