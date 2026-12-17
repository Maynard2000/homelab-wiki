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
| `node_events` | Activity/state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the Ansible callback plugin for Grafana annotations and AI time-window labeling. |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes + latest inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch hardware inventory for one node |
| `GET` | `/api/series?mins=60` | Query recent time-series rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert a 30s averaged metric sample |
| `POST` | `/api/events` | Record an activity/state-change annotation span |

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The `telemetry_payload.py` script in `lab-runner` orchestrates topology-aware telemetry collection. It merges node metadata from two sources:

- **`telemetry_cfg/node_metadata.json`** — base metadata (role badge, purpose, expected services).
- **`homelab-iac/profile_infra.yaml`** — live Ansible inventory overlay that augments `expected_services` from defined systemd units.

It also loads threshold definitions from `telemetry_cfg/thresholds.json` and hardware profiles via `hw_profile_loader.py` to score metrics and compute node health. When invoked with `live=True`, it calls `collect_telemetry()` to pull real-time data; otherwise it falls back to cached inventory.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|:--------|:-----|:-----|
| Telemetry Collector API | `8091` | `infra-pi-01` (`192.168.1.110`) |
| Grafana | `3000` | `infra-pi-01` (`192.168.1.110`) |
| Caddy Reverse Proxy | `443` | `192.168.1.2` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE-booted Alpine image, ensuring telemetry survives diskless reboots.

### Data Flow Summary

1. Agents POST 30-second averaged metrics to `infra-pi-01:8091/api/ingest`.
2. Raphael and Ansible workflows POST event annotations to `/api/events`.
3. Grafana reads `telemetry.db` directly via the `frser-sqlite-datasource` plugin.
4. Caddy at `192.168.1.2` terminates TLS and proxies `https://maynard-homelab.dev` to Grafana on port `3000`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journaling mode that allows concurrent reads while a write is in progress, improving performance for read-heavy workloads. |
| **DMI** | Desktop Management Interface — a standard for reporting hardware information (motherboard, BIOS, memory slots) exposed by the system firmware. |
| **UAS** | USB Attached SCSI — a protocol that can improve USB storage performance but is known to cause instability on certain bridge chips under load; disabled here via a kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard; VL805 is a common Raspberry Pi USB controller chip. |
| **PXE** | Preboot Execution Environment — a protocol for booting a machine over the network without a local disk, used here for diskless Alpine Pi nodes. |
| **LBU** | Alpine Linux's `lbu` (lbu = "Local Backup Utility") tool for committing changes to the diskless overlay so they persist across reboots. |
| **VRAM** | Video RAM — dedicated memory on a GPU used for framebuffers, compute workloads, and model weights. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput indicating how many read/write operations a disk can perform. |
| **TLS** | Transport Layer Security — the cryptographic protocol (successor to SSL) that encrypts traffic between clients and servers; terminated at Caddy. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from the initial letters of a phrase (e.g., RAM, CPU, GPU). |
| **Hub-and-Spoke** | A network topology where all agents (spokes) communicate with a central server (hub), simplifying management

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:02 AM EST.*
