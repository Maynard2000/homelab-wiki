# Node Deep-Dive: `worker-01`

## Overview

`worker-01` is a Raspberry Pi 4 Model B (Rev 1.1) running a diskless Alpine Linux configuration in the homelab. It carries the role **diskless-alpine-worker** and is designed to run stateless workloads via an immutable overlayroot filesystem. The node was renamed from `pi4-worker-01` to `worker-01` across telemetry metadata, triage, and inventory.

## Hardware Profile

| Spec | Detail |
|---|---|
| Model | Raspberry Pi 4 Model B Rev 1.1 |
| CPU | 4 cores, max 1.5 GHz (cur 1.1 GHz) |
| Network | eth0 @ 1000 Mb/s |
| MAC | `dc:a6:32:4e:56:be` |
| NIC Driver | bcmgenet |
| OS | Alpine Linux (diskless) |
| Init | OpenRC |

No GPU, PCI devices, or block devices are detected—consistent with a diskless configuration where the root filesystem lives in RAM via overlayroot.

## Endpoint & Addressing

| Node | IP | SSH Port |
|---|---|---|
| `worker-01` | `192.168.1.196` | via inventory |

All addressing resolves through the `homelab-iac` inventory (`~/homelab-iac/inventory.ini`). No hardcoded IPs or port literals are used in service configs—everything resolves through inventory variables.

## Role & Architecture

**Defined role:** `diskless-alpine-worker`

This node is intentionally stateless. The overlayroot mechanism mounts the root filesystem as a RAM-based overlay, meaning any writes are ephemeral and vanish on reboot. This makes the node ideal for:

- Disposable task execution
- Sandbox workloads that need guaranteed clean state
- Workloads where persistence is handled externally

**Future role:** `seaweedfs-volume` — planned but not yet deployed.

## Services

Currently, **no services are defined or detected** on `worker-01`. The node's service lists in both `profile_infra.yaml` and `worker-01.yaml` show empty arrays for `defined`, `detected`, and `future` services. The node is registered and active but operates as a bare worker node without persistent daemons.

## Deployment & Wiring

### How It's Managed

`worker-01` is governed through the `homelab-iac` repository:

- **Inventory:** Node metadata lives in `~/homelab-iac/inventory.ini` and is referenced via `${INVENTORY.worker-01.*}` variables in `profile_infra.yaml`.
- **Node YAML:** `worker-01.yaml` contains probed hardware facts (CPU, NIC, MAC) captured at `2026-12-06T08:51:43Z`.
- **Telemetry:** The `lab-runner/telemetry_payload.py` script reads inventory JSON, merges node metadata, and builds a topology map. `worker-01` appears with `role_badge: "WORKER"` and an empty `expected_services` list.

### Service Bringup (When Needed)

Per the Service Bringup SOP (`homelab-iac/docs/runbooks/service-bringup-sop.md`), deploying a service to `worker-01` would follow:

1. Create service directory on the node (e.g., `/opt/<service>`)
2. Deploy via Ansible playbooks (`~/homelab-iac/playbooks/<service>.yml`)
3. Start and enable using OpenRC (Alpine's init system)
4. Verify health and logs
5. Commit changes to `homelab-iac`

### State Semantics

The homelab uses a three-state model for drift tracking:

- **Defined:** Operator-authored intent (authoritative)
- **Detected:** Machine-observed reality (read-only, refreshed by discovery)
- **Future:** Planned work (excluded from drift calculations)

`worker-01` shows **drift: none**—defined and detected states are aligned.

## Data Flow

Since no services run on `worker-01`, it does not participate in active data flows (no RAG sync, no inference, no vector DB queries). It functions as a clean-slate execution target that can be provisioned on demand via Ansible.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA/Term | Meaning | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab (including `worker-01`) is declared in `homelab-iac`—no manual config |
| **RAG** | Retrieval-Augmented Generation | `worker-01` currently has no RAG services; other nodes (agx-orin) handle this |
| **SOP** | Standard Operating Procedure | The service bringup SOP defines how to safely deploy to nodes like this one |
| **NIC** | Network Interface Card | `worker-01` has one NIC (eth0) at 1 Gb/s via the bcmgenet driver |
| **YAML** | Yet Another Markup Language | Node profiles and inventory are stored as YAML files for human readability |
| **Ansible** | (proper noun) Automation tool | Used to deploy and configure services across nodes from `homelab-iac` playbooks |
| **OpenRC** | (proper noun) Init system | Alpine Linux uses OpenRC instead of systemd; service management differs |
| **Drift** | Configuration drift | Difference between defined intent and detected reality; `worker-01` has zero drift |
| **RAM overlay** | overlayroot filesystem | Root FS lives in memory; all writes are lost on reboot—key to statelessness |
| **MAC** | Media Access Control | Hardware address `dc:a6:32:4e:56:be` used for network identification |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:17 PM EST.*
