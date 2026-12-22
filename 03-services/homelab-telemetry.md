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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are coalesced into 30-second rolling averages and POSTed to the collector at `:8091`.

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
| `GET` | `/api/nodes` | List all enrolled nodes + latest hardware inventory JSON |
| `GET` | `/api/nodes/<node_id>` | Fetch hardware inventory for a single node |
| `GET` | `/api/series?mins=60` | Query recent time-series metric rows across all nodes |
| `POST` | `/api/inventory` | Upsert static hardware inventory for a node |
| `POST` | `/api/ingest` | Insert a 30-second averaged metric sample |
| `POST` | `/api/events` | Record an activity or state-change annotation span |

### Telemetry Payload Builder (`lab-runner/telemetry_payload.py`)

The `telemetry_payload.py` module in `lab-runner` orchestrates topology-aware telemetry assembly. It merges node metadata from two sources:

- **`telemetry_cfg/node_metadata.json`** — base metadata including `role_badge`, `purpose`, and `expected_services`.
- **`~/homelab-iac/profile_infra.yaml`** — infrastructure profile that augments `expected_services` by parsing defined service units per node.

The `build_topology_json(live=False)` function reads the Ansible inventory (`INV_JSON`), loads alerting thresholds from `telemetry_cfg/thresholds.json`, and calls `collect_telemetry()` for live data or falls back to stored values. It also integrates `hw_profile_loader` for hardware specs and `live_util_probe` for real-time utilization probes.

### Hardware & Netboot Operational Notes

- **USB mSATA Bridge Quirk (`infra-pi-01`)**: The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter requires `usb-storage.quirks=174c:55aa:u` in `/opt/infra/pxe/cmdline.txt` to disable UAS streams and prevent VL805 xHCI resets under write load.
- **Diskless Alpine Overlay Persistence**: Configuration and `/opt/homelab-telemetry` are persisted via `lbu include /opt/homelab-telemetry && lbu package` into the PXE boot image, ensuring telemetry survives reboots on diskless nodes.

## Deployment & Wiring

### Ports & Services

| Hostname (`IP`) | Service | Port |
|:----------------|:--------|:-----|
| `infra-pi-01` (`192.168.1.110`) | Telemetry collector API | `:8091` |
| `infra-pi-01` (`192.168.1.110`) | Grafana | `:3000` |
| Caddy proxy (`192.168.1.2`) | Reverse proxy (TLS) | `:443` |

### Data Flow

1. Agents on cluster nodes POST 30-second averaged metrics to `infra-pi-01:8091/api/ingest`.
2. Raphael and Ansible workflows POST state-change events to `:8091/api/events`.
3. Grafana reads `telemetry.db` directly via the `frser-sqlite-datasource` plugin (read-only).
4. Caddy at `192.168.1.2` terminates TLS for `https://maynard-homelab.dev` and proxies to Grafana.

### Persistence & Boot

On diskless Alpine Raspberry Pis, the telemetry agent and its configuration live in the Alpine `lbu` overlay and are baked into the PXE boot image. The `infra-pi-01` node uses a USB mSATA drive formatted ext4 at `/mnt/telemetry-data/` for the SQLite database, with the USB quirk applied at boot via the PXE cmdline to ensure stable write performance.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:-----|:-----------|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent readers and a single writer without locking the entire database. |
| **DMI** | Desktop Management Interface — standardized hardware identification data exposed by the BIOS/UEFI (manufacturer, serial, RAM slots). |
| **UAS** | USB Attached SCSI — a protocol for faster USB storage; disabled here via quirk to avoid xHCI controller resets. |
| **xHCI** | eXtensible Host Controller Interface — the USB 3.x host controller standard. |
| **PXE** | Preboot Execution Environment — network boot protocol used to boot diskless nodes. |
| **lbu** | Alpine Linux's `lbu` (Local Backup Utility) manages the persistent overlay on diskless/flash-based installations. |
| **VRAM** | Video RAM — memory on the GPU, tracked separately from system RAM for AI workload sizing. |
| **TLS** | Transport Layer Security — cryptographic protocol providing encrypted communication (HTTPS). |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from initial letters (e.g., CPU

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:15 AM EST.*
