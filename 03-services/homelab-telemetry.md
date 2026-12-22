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
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, block devices, NIC speeds) |
| `node_metrics` | 30s rolling averages (`cpu_pct`, `ram_pct`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, etc.) |
| `node_events` | Activity/state-change markers (`event_type`, `label`, `meta_json`) for Grafana annotations |

`node_inventory` is upserted on boot and every 6 hours. `node_metrics` receives continuous 30-second samples. `node_events` are emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for time-window labeling.

### Collector API (`:8091`)

| Method | Path | Purpose |
|:------|:-----|:--------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory JSON |
| `GET` | `/api/series?mins=60` | Query recent metric rows |
| `POST` | `/api/inventory` | Upsert hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity annotation span |

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The `build_topology_json()` function assembles a live topology view by merging:

- **`INV_JSON`** — node inventory from the collector
- **`THRESH_JSON`** (`telemetry_cfg/thresholds.json`) — scoring thresholds per metric
- **`META_JSON`** (`telemetry_cfg/node_metadata.json`) — role badges, purpose, expected services
- **`profile_infra.yaml`** (`~/homelab-iac/`) — live service definitions merged into metadata

The `_merged_meta()` helper overlays `profile_infra.yaml` service definitions onto `node_metadata.json`, ensuring expected-services lists stay current with Ansible-defined state. Health scoring uses `score_metric()` and `compute_node_health()` from `eval_thresholds`, with live utilization probes via `live_util_probe.collect_live_util()`.

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot archive.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|:--------|:-----|:-----|
| Telemetry Server | `8091` | `infra-pi-01` (`192.168.1.110`) |
| Grafana | `3000` | `infra-pi-01` (`192.168.1.110`) |
| Caddy Reverse Proxy | `443` | `192.168.1.2` |

### Data Flow

1. Agents POST to `infra-pi-01:8091/api/ingest` every 30 seconds.
2. The collector writes to `/mnt/telemetry-data/telemetry.db` (SQLite WAL mode).
3. Grafana reads the database directly via `frser-sqlite-datasource` — no intermediate API layer.
4. Caddy at `192.168.1.2` terminates TLS for `https://maynard-homelab.dev` and proxies to Grafana `:3000`.

### Persistence on Diskless Nodes

For diskless Alpine Raspberry Pis, telemetry agent code lives at `/opt/homelab-telemetry` and is baked into the Alpine boot image using `lbu` (Alpine's local backup utility). The PXE-served `cmdline.txt` includes the USB storage quirk to ensure reliable mSATA writes on `infra-pi-01`.

### Integration Points

- **Raphael** queries `/api/nodes/<node_id>` for hardware specs during `REFRESH SPECS` workflows.
- **Ansible callback plugin** (`homelab-iac`) emits events to `/api/events` for deployment annotations visible in Grafana.
- **`lab-runner`** consumes the topology JSON for health scoring and AI right-sizing decisions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — SQLite journaling mode allowing concurrent reads during writes |
| **DMI** | Desktop Management Interface — standardized hardware identification data (SMBIOS) |
| **UAS** | USB Attached SCSI — protocol enabling command queuing over USB; disabled here for stability |
| **xHCI** | eXtensible Host Controller Interface — modern USB 3.x host controller standard |
| **PXE** | Preboot Execution Environment — network boot protocol used for diskless nodes |
| **lbu** | Local Backup Utility — Alpine Linux tool for persisting changes in diskless setups |
| **VRAM** | Video RAM — memory dedicated to GPU workloads |
| **IOPS** | Input/Output Operations Per Second — disk throughput metric |
| **NIC** | Network Interface Controller — physical or virtual network adapter |
| **TLS** | Transport Layer Security — encryption protocol for HTTPS connections |
| **SMBIOS** | System Management BIOS — table of hardware info exposed by firmware |
| **GPU** | Graphics Processing Unit — parallel processor used for AI/graphics workloads |
| **PXE** | Preboot eXec

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:26 PM EST.*
