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

### Telemetry Server & Collector API

The server on `infra-pi-01` listens on port `8091` and exposes a REST API under `/telemetry-api/*`:

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series across nodes |
| `POST` | `/api/inventory` | Upsert static hardware specs |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` contains three tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Lightweight activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Payload Assembly (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` orchestrates topology-aware telemetry payloads. It merges data from multiple sources:

- **`INV_JSON`** — Node inventory from the topology module.
- **`thresholds.json`** (`telemetry_cfg/thresholds.json`) — Scoring thresholds for metric evaluation.
- **`node_metadata.json`** (`telemetry_cfg/node_metadata.json`) — Per-node role badges, purpose descriptions, and expected services.
- **`profile_infra.yaml`** (`~/homelab-iac/profile_infra.yaml`) — Infrastructure profile that augments node metadata with defined services from the Ansible inventory.

The `_merged_meta()` function combines `node_metadata.json` with `profile_infra.yaml`, extracting `expected_services` from each node's defined service units. The `build_topology_json()` function assembles the full topology payload, optionally collecting live telemetry via `collect_live_util`.

### Hardware & Netboot Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot image, ensuring telemetry survives diskless reboots.

## Deployment & Wiring

### Ports & Network

| Host | Port | Service |
|------|------|---------|
| `infra-pi-01` (`192.168.1.110`) | `8091` | Telemetry collector API |
| `infra-pi-01` (`192.168.1.110`) | `3000` | Grafana dashboard |
| Caddy (`192.168.1.2`) | `443` | Reverse proxy → Grafana |

### Service Bringup

The telemetry server runs as a systemd service on `infra-pi-01`. For diskless Alpine nodes, the agent is baked into the PXE boot overlay via `lbu` packaging, ensuring it starts automatically on every boot without persistent local storage.

### Ansible Integration

The `homelab-iac` project integrates with the telemetry system through a callback plugin that emits `POST /api/events` entries during playbook runs. This provides Grafana annotations correlating deployment activity with system metrics, enabling AI-driven time-window labeling for right-sizing decisions.

### Grafana Access

Grafana reads the SQLite database directly (no intermediate API layer) using the `frser-sqlite-datasource` plugin. Access is proxied through Caddy at `https://maynard-homelab.dev`, providing TLS termination and public-facing access to dashboards.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, preventing lock contention. |
| **DMI** | Desktop Management Interface — a standard for reporting hardware information (serial numbers, BIOS, memory slots) exposed by the motherboard. |
| **UAS** | USB Attached SCSI — a protocol that enables command queuing over USB but can cause instability with certain bridge chips; disabled here via quirk. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3.x host controller standard; VL805 is a common chip with known reset issues under load. |
| **PXE** | Preboot Execution Environment — a protocol for booting machines over the network without local storage. |
| **lbu** | Alpine's `lbu` (Local Backup Utility) — manages the persistent overlay on diskless Alpine Linux installations. |
| **VRAM** | Video RAM — dedicated memory on a GPU, tracked here for AI workload right-sizing. |
| **stdlib-only** | A Python program that uses only the standard library with no third-party pip dependencies

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:07 PM EST.*
