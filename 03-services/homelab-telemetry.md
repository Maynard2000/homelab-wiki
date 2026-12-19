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

The server on `infra-pi-01` listens on port `8091` and exposes a REST API:

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List all enrolled nodes |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series across nodes |
| `POST` | `/api/inventory` | Upsert static hardware specs |
| `POST` | `/api/ingest` | Insert 30s averaged metric |
| `POST` | `/api/events` | Record activity/state annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses WAL mode and contains three tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI, CPU topology, RAM slots, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Payload & Topology Integration

The `telemetry_payload.py` module in `lab-runner` orchestrates topology-aware telemetry. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, enriching each node entry with `role_badge`, `purpose`, and `expected_services`. The `build_topology_json()` function reads the Ansible inventory (`INV_JSON`), applies thresholds from `telemetry_cfg/thresholds.json`, and optionally collects live utilization via `live_util_probe.collect_live_util`. Hardware specs are loaded through `hw_profile_loader.load_hw_specs`, and node health is scored via `eval_thresholds.compute_node_health`.

## Deployment & Wiring

### Ports & Services

| Host | Service | Port |
|------|---------|------|
| `infra-pi-01` (`192.168.1.110`) | Telemetry server | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `:3000` |
| `192.168.1.2` | Caddy reverse proxy | `:443` |

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless node reboots.

### Data Flow

1. Agents POST to `/api/ingest` every 30 seconds with averaged metrics.
2. Raphael and Ansible workflows POST to `/api/events` for annotation spans.
3. Hardware inventory is upserted via `/api/inventory` on boot and every 6 hours.
4. Grafana reads `telemetry.db` directly (read-only) and renders dashboards.
5. Caddy terminates TLS at `192.168.1.2` and proxies to Grafana on `:3000`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads while a write is in progress, preventing lock contention. |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI (manufacturer, serial, board info). |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB for faster storage, but known to cause resets on certain bridge chips. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard; the VL805 is a common Raspberry Pi variant. |
| **PXE** | Preboot Execution Environment — network booting protocol allowing diskless machines to load an OS image over the network. |
| **LBU** | Alpine Linux's `lbu` (lbu = "Local Backup Utility") — manages the persistent overlay on diskless Alpine installations. |
| **VRAM** | Video RAM — dedicated memory on a GPU used for framebuffers, model weights, and compute buffers. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput counting read/write operations. |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication (successor to SSL). |
| **RAG** | Retrieval-Augmented Generation — an AI pattern combining retrieved documents with LLM generation for grounded answers. |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like CPU, RAM, NIC used as defined terms. |
| **NIC** | Network Interface Controller — hardware providing network connectivity (Ethernet, Wi-Fi). |
| **Hub-and-Spoke** | A topology where all agents (spokes) report to a central server (hub), simplifying collection and management. |
| **Rolling Average**

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:06 AM EST.*
