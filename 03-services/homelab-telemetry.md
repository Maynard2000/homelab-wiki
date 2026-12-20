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

Each node runs a lightweight Python agent (stdlib-only, no pip dependencies) that samples CPU, memory, disk I/O, network throughput, GPU utilization, VRAM, power draw, and temperature. Samples are collected at 2-second granularity and averaged into 30-second rolling windows before being POSTed to the collector at `/api/ingest`.

### Telemetry Server & Collector API

The server on `infra-pi-01` listens on port `8091` and exposes a REST-style API:

| Method | Path | Purpose |
|:---|:---|:---|
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/nodes` | List enrolled nodes + inventory |
| `GET` | `/api/nodes/<id>` | Single-node hardware inventory |
| `GET` | `/api/series?mins=60` | Recent time-series metric rows |
| `POST` | `/api/inventory` | Upsert static hardware inventory |
| `POST` | `/api/ingest` | Insert 30s averaged metric sample |
| `POST` | `/api/events` | Record activity/state-change annotation |

### SQLite Schema

The database at `/mnt/telemetry-data/telemetry.db` uses WAL mode and contains three tables:

- **`node_inventory`** — Static/slow-changing hardware specs (DMI/device-tree, CPU topology & max MHz, `dmidecode` RAM slots/part numbers, block devices, NIC link speeds). Upserted on boot and every 6 hours.
- **`node_metrics`** — 30-second rolling averages: `cpu_pct`, `cpu_mhz`, `ram_pct`, `tmpfs_pct`, `disk_iops`, `net_mbps`, `gpu_pct`, `vram_pct`, `gpu_watts`, `temp_c`, `storage_temp_c`, `throttled`, `top_cpu_proc`, `top_mem_proc`.
- **`node_events`** — Lightweight activity and state-change markers (`ts`, `end_ts`, `event_type`, `label`, `meta_json`) emitted by Raphael workflows and the `homelab-iac` Ansible callback plugin for Grafana annotations and AI time-window labeling.

### Payload Assembly (`telemetry_payload.py`)

The `lab-runner` module `telemetry_payload.py` orchestrates topology-aware telemetry payloads. It merges node metadata from two sources:

1. **`telemetry_cfg/node_metadata.json`** — Static metadata (role badge, purpose, expected services).
2. **`homelab-iac/profile_infra.yaml`** — Live infrastructure profile defining per-node services.

The `_merged_meta()` function overlays services defined in `profile_infra.yaml` onto the static metadata, ensuring expected-services lists stay current without manual JSON edits. The `build_topology_json()` function reads the Ansible inventory (`INV_JSON`), loads thresholds from `telemetry_cfg/thresholds.json`, and optionally collects live utilization via `live_util_probe.collect_live_util()`.

### Grafana & Caddy

Grafana reads the SQLite database directly (no intermediate exporter) using the `frser-sqlite-datasource` plugin. Caddy at `192.168.1.2` reverse-proxies `https://maynard-homelab.dev` to Grafana on `:3000`, providing TLS termination and public access.

## Deployment & Wiring

### Ports

| Service | Port | Host |
|:---|:---|:---|
| Telemetry Server | `8091` | `infra-pi-01` (`192.168.1.110`) |
| Grafana | `3000` | `infra-pi-01` (`192.168.1.110`) |
| Caddy (TLS proxy) | `443` | `192.168.1.2` |

### Diskless Alpine Persistence

`infra-pi-01` runs diskless Alpine Linux with a USB mSATA extension. The telemetry agent and server are persisted into the Alpine boot image via:

```sh
lbu include /opt/homelab-telemetry && lbu package
```

The resulting commit is written into `/opt/infra/pxe/` for netboot delivery.

### USB mSATA Bridge Quirk

The ASMedia ASMT1051 (`174c:55aa`) USB3-to-mSATA adapter on `infra-pi-01` requires a kernel quirk to disable UAS streams and prevent VL805 xHCI resets under write load. This is configured in `/opt/infra/pxe/cmdline.txt`:

```
usb-storage.quirks=174c:55aa:u
```

### Ansible Integration

The `homelab-iac` project includes an Ansible callback plugin that emits `POST /api/events` entries during playbook runs, providing Grafana annotations correlated with deployment activity. Node service definitions in `profile_infra.yaml` feed into the telemetry metadata merge, keeping expected-services lists synchronized with infrastructure-as-code state.

### Key File Paths

| Path | Role |
|:---|:---|
| `/mnt/telemetry-data/telemetry.db` | SQLite WAL database |
| `/opt/homelab-telemetry` | Agent + server install dir |
| `telemetry_cfg/thresholds.json` | Alert/scoring thresholds |
| `telemetry_cfg/node_metadata.json` | Static node metadata |
| `~/homelab-iac/profile_infra.yaml` | Live infra service defs |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **WAL** | Write-Ahead Logging — a SQLite journal mode that allows concurrent reads while a write is in progress, preventing lock contention. |
| **DMI** | Desktop Management Interface — a standard for reporting hardware identity (manufacturer, serial, BIOS info) exposed by the motherboard. |
| **UAS** | USB Attached SCSI — a protocol that can cause instability on certain USB-to-SATA bridges; disabled here via kernel quirk. |
| **xHCI** | eXtensible Host Controller Interface — the modern USB 3.x host controller standard; VL805 is a common VIA chip implementing it. |
| **PXE** | Preboot Execution Environment — a protocol for booting a machine over the network without a local OS disk. |
| **LBU** |

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:55 PM EST.*
