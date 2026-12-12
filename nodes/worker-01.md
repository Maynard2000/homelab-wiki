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

Currently, **no services are defined or detected** on `worker-01`. The node's service lists in both `profile_infra.yaml` and `worker-01.yaml` show empty arrays for `defined`, `detected`, and `future`. The node is in a clean, idle state with no running daemons.

## Telemetry & Discovery

The node is registered in the homelab inventory and is probed by the telemetry pipeline (`lab-runner/telemetry_payload.py`). The telemetry system:

- Reads `inventory.json` to enumerate all registered nodes
- Merges metadata from `profile_infra.yaml` (role badges, expected services)
- Collects live telemetry or falls back to cached snapshots
- Builds a topology JSON for dashboard and triage consumption

For `worker-01`, the telemetry entry defaults to a `WORKER` role badge with an empty `expected_services` list, which matches the empty service arrays in the node YAML.

## Deployment & Wiring

`worker-01` is managed through the `homelab-iac` Ansible repository. Per the **Service Bringup SOP** (`service-bringup-sop.md`), deploying a service to this node would follow these steps:

1. **Select node** — `worker-01` is listed as a valid target alongside `orin` and `appliance`.
2. **Prepare directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — Use playbooks from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start service** — Enable and start using OpenRC (Alpine's init system, not systemd).
5. **Verify** — Health check, log review, and rollback if needed.

Because the node uses OpenRC rather than systemd, service units are OpenRC init scripts rather than `.service` unit files. Any future service deployment must account for this difference.

## Drift Status

Per `profile_infra.yaml`, the node's drift status is **none** — defined, detected, and future states are all aligned. The node is healthy and matches its declared intent.

## Summary

`worker-01` is a minimal, stateless Raspberry Pi 4 node. It runs no services today but is fully registered in inventory, reachable at `192.168.1.196`, and ready to accept workloads via Ansible. Its diskless overlayroot design guarantees a clean slate on every reboot, making it a reliable sandbox or ephemeral compute target.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab, including `worker-01`, is declared in `homelab-iac` using YAML and Ansible. |
| **SOP** | Standard Operating Procedure | The Service Bringup SOP defines the exact steps to deploy anything to `worker-01`. |
| **NIC** | Network Interface Card | `worker-01`'s NIC (bcmgenet driver) provides its 1 Gb/s eth0 connection. |
| **RAM** | Random-Access Memory | The overlayroot filesystem lives entirely in RAM, making writes ephemeral. |
| **YAML** | YAML Ain't Markup Language | Node configs (`worker-01.yaml`, `profile_infra.yaml`) use YAML format. |
| **JSON** | JavaScript Object Notation | Telemetry topology and inventory snapshots use JSON. |
| **MAC** | Media Access Control | The MAC address `dc:a6:32:4e:56:be` uniquely identifies `worker-01` on the network. |
| **SSH** | Secure Shell | Remote access to `worker-01` uses SSH, with the port resolved via inventory variables. |
| **FQDN** | Fully Qualified Domain Name | Each node's FQDN resolves through inventory variables for consistent addressing. |
| **Drift** | Configuration Drift | Drift = mismatch between declared intent (`defined`) and observed reality (`detected`). `worker-01` has zero drift. |
| **OpenRC** | Open Run Control | Alpine Linux's init system; manages services via init scripts instead of systemd units. |
| **Overlayroot** | RAM-based root overlay | Mounts a writable RAM layer over a read-only base, ensuring all writes vanish on reboot. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:37 AM EST.*
