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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals. Every 30 seconds it computes rolling averages and POSTs them to the collector's `/api/ingest` endpoint.

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses three core tables:

| Table | Contents |
|:------|:---------|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds) |
| `node_metrics` | 30s rolling averages (`cpu_pct`, `ram_pct`, `gpu_pct`, `temp_c`, etc.) |
| `node_events` | Activity/state-change markers for Grafana annotations |

`node_inventory` is upserted on boot and every 6 hours. `node_metrics` captures `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, and `top_mem_proc`. `node_events` records `ts`, `end_ts`, `event_type`, `label`, and `meta_json` emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin.

### Collector API (`:8091`)

| Method | Path | Purpose |
|:-------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | All enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single node inventory |
| `GET` | `/api/series?mins=60` | Recent time-series rows |
| `POST` | `/api/inventory` | Upsert hardware inventory |
| `POST` | `/api/ingest` | Insert metric sample |
| `POST` | `/api/events` | Record annotation span |

### Telemetry Payload Builder

The `lab-runner/telemetry_payload.py` module orchestrates topology-aware telemetry assembly. It merges node metadata from `telemetry_cfg/node_metadata.json` with service definitions from `homelab-iac/profile_infra.yaml`, producing enriched topology JSON. Key inputs include:

- `telemetry_cfg/thresholds.json` — scoring thresholds for health evaluation
- `telemetry_cfg/node_metadata.json` — role badges, purpose, expected services
- `~/homelab-iac/profile_infra.yaml` — live service definitions per node
- `topology.py` / `INV_JSON` — cluster inventory source

The `_merged_meta()` function cross-references Ansible-defined services against static metadata, ensuring `expected_services` stays current without manual edits.

### Hardware & Netboot Notes

**USB mSATA Bridge Quirk (`infra-pi-01`):** The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.

**Diskless Alpine Overlay Persistence:** Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive, ensuring telemetry survives diskless reboots.

## Deployment & Wiring

### Ports & Endpoints

| Service | Port | Role |
|:--------|:-----|:-----|
| Telemetry Server | `8091` | Ingest + API |
| Grafana | `3000` | Dashboard UI |
| Caddy | `443` | TLS reverse proxy |

### Data Flow

1. Agents POST to `infra-pi-01:8091/api/ingest` every 30 seconds.
2. Raphael and Ansible POST events to `/api/events` for annotation correlation.
3. Grafana queries `telemetry.db` read-only via the `frser-sqlite-datasource` plugin.
4. Caddy at `192.168.1.2` terminates TLS and proxies `https://maynard-homelab.dev` to Grafana.

### Persistence & Recovery

On `infra-pi-01`, the SQLite WAL-mode database lives on the USB mSATA mount at `/mnt/telemetry-data/`. The USB quirk prevents I/O stalls that would corrupt WAL frames. Alpine's `lbu` overlay system ensures the telemetry agent binary and config survive netboot cycles on diskless Pi nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode allowing concurrent reads during writes by staging changes in a separate file before committing. |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI (serial numbers, board info). |
| **UAS** | USB Attached SCSI — a protocol enabling command queuing over USB; disabled here via quirk to avoid resets on the ASMedia bridge. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3+ host controller standard (Intel-defined). |
| **PXE** | Preboot Execution Environment — network booting protocol allowing diskless machines to load an OS image over the network. |
| **lbu** | Alpine Linux's `lbu` (Local Backup Utility) — manages the persistent overlay layer on diskless/alpine configurations. |
| **Hub-and-spoke** | A topology where all agents (spokes) send data to a central server (hub) rather than peer-to-peer. |
| **stdlib-only** | Python code using only the standard library — no third-party pip packages required, reducing deployment complexity. |
| **VRAM** | Video RAM — memory dedicated to GPU framebuffers and compute workloads. |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication (successor to SSL). |
| **Raphael** | The AI assistant/workflow engine that emits events and queries telemetry for right-sizing decisions. |
| **Ansible callback plugin** | A plugin that hooks into Ansible's execution lifecycle to automatically log events to

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:53 PM EST.*
