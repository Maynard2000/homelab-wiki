# homelab-telemetry

## Purpose & Architecture

The `homelab-telemetry` project is a lightweight, zero-dependency telemetry pipeline built for workload correlation and AI right-sizing across a mixed fleet of x86 Ubuntu nodes, NVIDIA Jetson boards, and diskless Alpine Raspberry Pis. It collects hardware metrics, stores them in a SQLite WAL-mode database, and surfaces them through Grafana dashboards accessible at `https://maynard-homelab.dev`.

### Architecture Overview

The system follows a three-tier hub-and-spoke model:

1. **[Telemetry](/glossary#telemetry) Agents** run on every cluster node as a Python [stdlib-only](/glossary#stdlib-only) service. They sample system metrics at 2-second intervals and emit 30-second rolling averages via HTTP POST to the central collector.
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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature at 2-second intervals, then emits a 30-second rolling average via `POST /api/ingest` to the collector.

### SQLite Schema (`/mnt/telemetry-data/telemetry.db`)

| Table | Contents |
|:---|:---|
| `node_inventory` | Static hardware specs (DMI, CPU topology, RAM slots, NIC speeds); upserted on boot + every 6h |
| `node_metrics` | 30s rolling averages: `cpu_pct`, `ram_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc` |
| `node_events` | Activity/state-change spans (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) for Grafana annotations and AI time-window labeling |

### Collector API (`:8091`)

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | All enrolled nodes + latest inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change annotation |

### Telemetry Payload & Topology Integration

The `lab-runner/telemetry_payload.py` module orchestrates topology-aware telemetry. It merges node metadata from two sources:

- **`telemetry_cfg/node_metadata.json`** — static per-node metadata (role badge, purpose, expected services).
- **`homelab-iac/profile_infra.yaml`** — live Ansible-defined service lists per node, merged at runtime via `_merged_meta()`.

The `build_topology_json()` function reads the Ansible inventory (`INV_JSON`), loads alerting thresholds from `telemetry_cfg/thresholds.json`, and optionally calls `collect_telemetry()` for live data. It also integrates `eval_thresholds` for per-node health scoring and `hw_profile_loader` for hardware spec context.

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot image.

## Deployment & Wiring

### Ports & Services

| Host | Port | Service |
|:---|:---|:---|
| `infra-pi-01` (`192.168.1.110`) | `:8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `:3000` | Grafana dashboard |
| Caddy (`192.168.1.2`) | `:443` | Reverse proxy → `maynard-homelab.dev` |

### Data Flow

1. Agents on all cluster nodes POST 30-second rolling averages to `infra-pi-01:8091/api/ingest`.
2. Raphael workflows and the `homelab-iac` Ansible callback plugin POST state-change annotations to `/api/events`.
3. Grafana reads `telemetry.db` directly (read-only) via the `frser-sqlite-datasource` plugin.
4. Caddy terminates TLS at `192.168.1.2` and proxies `https://maynard-homelab.dev` to Grafana on `:3000`.

### Persistence & Boot

On `infra-pi-01` (diskless Alpine), the telemetry server and its configuration are baked into the PXE boot image via `lbu package`. The SQLite database lives on the USB mSATA mount at `/mnt/telemetry-data/`, which requires the UAS quirk to remain stable under sustained write load.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journaling mode that allows concurrent reads while a write is in progress, preventing lock contention. |
| **DMI** | Desktop Management Interface — standardized data about hardware (motherboard, BIOS, memory slots) exposed by the firmware. |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain USB-to-SATA bridges; disabled here via a kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3.x controller standard; VL805 is a common chip with known reset issues. |
| **PXE** | Preboot Execution Environment — booting a machine over the network instead of from local storage. |
| **lbu** | `lbu` (Laptop Backupper Utility) — Alpine Linux tool for persisting changes to a diskless system's overlay into the boot image. |
| **stdlib-only** | Using only Python's standard library with no third-party pip-installed dependencies. |
| **VRAM** | Video RAM — memory dedicated to a GPU's framebuffer and compute workloads. |
| **IOPS** | Input/Output Operations Per Second — a measure of storage throughput. |
| **TLS** | Transport Layer Security — encryption protocol used by Caddy to serve HTTPS. |
| **RAG** | Retrieval-Augmented Generation — a pattern where external knowledge is fetched and injected into an AI prompt for grounding. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:44 AM EST.*
