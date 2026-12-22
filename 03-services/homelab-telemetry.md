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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals. Every 30 seconds it computes rolling averages and POSTs them to the collector at `/api/ingest`.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:------|:---------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, NIC speeds) |
| `node_metrics` | 30s rolling averages (`cpu_pct`, `ram_pct`, `gpu_pct`, etc.) |
| `node_events` | Activity/state-change markers for Grafana annotations |

`node_inventory` is upserted on boot and every 6 hours. `node_metrics` captures `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, and `top_mem_proc`. `node_events` records `ts`, `end_ts`, `event_type`, `label`, and `meta_json` spans emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin.

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/series?mins=60` | Query recent metric rows |
| `POST` | `/api/inventory` | Upsert hardware inventory |
| `POST` | `/api/ingest` | Insert averaged metric sample |
| `POST` | `/api/events` | Record activity annotation span |

### Telemetry Payload Builder (`lab-runner`)

The `telemetry_payload.py` module in `lab-runner` orchestrates topology-aware payload construction. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `~/homelab-iac/profile_infra.yaml`, scoring metrics against thresholds in `telemetry_cfg/thresholds.json`. The `build_topology_json()` function reads the inventory JSON, loads hardware profiles via `hw_profile_loader`, and optionally collects live utilization probes via `live_util_probe.collect_live_util()`.

## Deployment & Wiring

### Ports & Network

| Host | Port | Service |
|:-----|:-----|:--------|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboard |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → Grafana |

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`):** The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence:** Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot image, ensuring telemetry survives diskless reboots.

### Key File Paths

| Path | Role |
|:-----|:-----|
| `/mnt/telemetry-data/telemetry.db` | SQLite WAL database |
| `/opt/homelab-telemetry` | Agent/server install dir |
| `telemetry_cfg/thresholds.json` | Metric scoring thresholds |
| `telemetry_cfg/node_metadata.json` | Per-node role/purpose metadata |
| `~/homelab-iac/profile_infra.yaml` | IaC node/service definitions |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — standardized hardware identification data from firmware |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here for stability |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless nodes |
| **LBU** | Alpine Linux's `lbu` (lbu = "Local Backup Utility") — manages diskless overlay persistence |
| **IaC** | Infrastructure as Code — declarative configuration managed via tools like Ansible |
| **VRAM** | Video RAM — dedicated memory on a GPU |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric |
| **NIC** | Network Interface Controller — physical or virtual network adapter |
| **GPU** | Graphics Processing Unit — parallel compute device used for AI workloads |
| **Raphael** | The AI assistant that emits event annotations and queries telemetry for right-sizing |

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:44 PM EST.*
