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

### Telemetry Server & Collector API

The server listens on port `8091` and exposes a REST API for ingestion and querying:

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/series?mins=60` | Query recent metric rows |
| `POST` | `/api/inventory` | Upsert hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric |
| `POST` | `/api/events` | Record activity annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses WAL mode and contains three tables:

- **`node_inventory`**: Static hardware specs (DMI/device-tree, CPU topology, RAM slots, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`**: 30-second rolling averages including `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, and `top_mem_proc`.
- **`node_events`**: Activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Telemetry Payload Builder

The `telemetry_payload.py` module in `lab-runner` orchestrates topology-aware telemetry. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, producing a unified view of each node's role badge, purpose, and expected services. The `build_topology_json()` function reads the Ansible inventory, applies threshold scoring from `telemetry_cfg/thresholds.json`, and optionally collects live utilization probes for real-time health assessment.

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry state survives diskless reboots.

## Deployment & Wiring

### Ports & Services

| Hostname | Port | Service |
|----------|------|---------|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboards |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → Grafana |

### Data Flow

1. Agents on each cluster node POST 30-second averaged metrics to `infra-pi-01:8091/api/ingest`.
2. Hardware inventory is upserted via `POST /api/inventory` on boot and every 6 hours.
3. Raphael and Ansible workflows emit event annotations via `POST /api/events` for Grafana timeline markers.
4. Grafana reads directly from the SQLite database using the `frser-sqlite-datasource` plugin—no intermediate API layer needed for dashboards.
5. Caddy at `192.168.1.2` terminates TLS for `https://maynard-homelab.dev` and proxies to Grafana on `:3000`.

### Configuration Files

- `telemetry_cfg/thresholds.json` — Metric thresholds for health scoring
- `telemetry_cfg/node_metadata.json` — Per-node role badges, purposes, expected services
- `homelab-iac/profile_infra.yaml` — Infrastructure profile defining node services (merged with metadata at runtime)
- `/opt/infra/pxe/cmdline.txt` — Kernel boot parameters including USB quirks for `infra-pi-01`

### Integration with homelab-iac

The `homelab-iac` Ansible callback plugin emits events to the telemetry server, creating annotation spans in Grafana that correlate deployment activity with system metrics. This enables AI-driven right-sizing by providing labeled time windows where specific workloads were active, making it possible to identify actual resource utilization patterns rather than relying on static capacity planning.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, improving performance for read-heavy workloads |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI |
| **UAS** | USB Attached SCSI — a protocol that can cause instability with certain USB-to-SATA bridges; disabled via kernel quirk here |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard |
| **PXE** | Preboot Execution Environment — network booting protocol used for diskless nodes |
| **LBU** | Alpine Linux's `lbu` (Local Backup Utility) — manages persistent configuration overlays on diskless Alpine systems |
| **VRAM** | Video RAM — dedicated memory on a GPU |
| **IOPS** | Input/Output Operations Per Second — a measure of storage performance |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication (successor to SSL) |
| **REST** |

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:55 AM EST.*
