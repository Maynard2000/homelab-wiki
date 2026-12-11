# Node Deep-Dive: `worker-01`

## Overview

`worker-01` is a Raspberry Pi 4 Model B (Rev 1.1) running a diskless Alpine Linux configuration in the homelab. It carries the role **diskless-alpine-worker** and is designed to run stateless workloads via an immutable overlayroot filesystem, with a verified `reset_sandbox` tool for clean-slate recovery. The node was renamed from `pi4-worker-01` to `worker-01` across telemetry metadata, triage, and inventory.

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

Currently, **no services are defined or detected** on `worker-01`. The node's service lists in `profile_infra.yaml` are all empty:

- **Defined:** `[]`
- **Detected:** `[]`
- **Future:** `[]`

This is by design. The node's role as a diskless worker means it does not host persistent services. Instead, it is available for task dispatch and sandbox execution when needed.

## Telemetry & Discovery

The node is registered in the homelab inventory and participates in telemetry collection. The `telemetry_payload.py` script builds a topology JSON by reading the inventory and merging node metadata. For `worker-01`, the telemetry metadata defaults to:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty, consistent with no defined services)

The node's hardware profile was probed on `2026-12-06T08:51:43Z`, confirming its current state.

## Deployment & Wiring

### How It's Managed

`worker-01` is managed through the `homelab-iac` repository. Its configuration lives in:

- **Node YAML:** `worker-01.yaml` — hardware specs, probed data
- **Profile entry:** `profile_infra.yaml` — role, services, status, drift tracking

### State Semantics

The homelab uses a three-state model for tracking node configuration:

- **Defined:** Operator-authored intent; authoritative.
- **Detected:** Machine-observed reality; read-only, refreshed by discovery.
- **Future:** Planned work; excluded from drift calculations.

For `worker-01`, all three states show `active` with **drift: none**, meaning the node's actual state matches its intended configuration perfectly.

### Service Bringup (When Needed)

If services are ever deployed to `worker-01`, the standard operating procedure from `service-bringup-sop.md` applies:

1. Select the node (`worker-01` is listed as a valid target)
2. Create the service directory on the node (e.g., `/opt/<service>`)
3. Deploy via Ansible playbooks (`~/homelab-iac/playbooks/<service>.yml`)
4. Start and enable using OpenRC (this node uses OpenRC, not systemd)
5. Verify via health check and logs

### Network Integration

The node connects via `eth0` at 1000 Mb/s. All service endpoints and ports resolve through inventory variables—no hardcoded addresses. This means if `worker-01` ever hosts a service, its port bindings will be defined in the inventory and referenced via `${INVENTORY.worker-01.*}` variables.

## Current Status Summary

| Attribute | Value |
|---|---|
| Registered | `true` |
| Status (defined) | `active` |
| Status (detected) | `active` |
| Drift | `none` |
| Loaded models | None |
| Services running | None |

`worker-01` is a clean, stateless node ready for task dispatch. Its diskless Alpine configuration ensures it always boots to a known-good state, making it reliable for ephemeral workloads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab, including `worker-01`, is defined in Git (`homelab-iac`). No manual config—everything is version-controlled and reproducible. |
| **RAM** | Random Access Memory | `worker-01`'s root filesystem lives in RAM via overlayroot. This is why it's stateless—no writes persist across reboots. |
| **NIC** | Network Interface Card | The `bcmgenet` driver on `eth0` provides the node's 1000 Mb/s network connectivity. |
| **SOP** | Standard Operating Procedure | The `service-bringup-sop.md` runbook defines the exact steps for deploying services to any node, including `worker-01`. |
| **YAML** | Yet Another Markup Language | Node configs (`worker-01.yaml`, `profile_infra.yaml`) use YAML for human-readable, structured configuration. |
| **JSON** | JavaScript Object Notation | Telemetry topology is built as JSON by `telemetry_payload.py` for machine consumption. |
| **Drift** | Configuration Drift | The gap between "defined" (intended) and "detected" (actual) state. `worker-01` has zero drift—perfect alignment. |
| **OpenRC** | Open Run Command | The init system on Alpine Linux (as opposed to systemd on other nodes). Services are managed differently. |
| **Ansible** | Ansible (automation tool) | Playbooks in `homelab-iac` handle service deployment across nodes, including future deployments to `worker-01`. |
| **MAC** | Media Access Control | The unique hardware address (`dc:a6:32:4e:56:be`) identifying `worker-01` on the local network. |
| **GPU** | Graphics Processing Unit | Not present on `worker-01`—this node handles no AI/ML inference workloads. |
| **PCI** | Peripheral Component Interconnect | No PCI devices detected, consistent with the Pi 4's integrated-only architecture. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:20 AM EST.*
