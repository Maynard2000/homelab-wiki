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

The node is registered in the homelab inventory and participates in telemetry collection. The `telemetry_payload.py` script reads the inventory JSON, merges node metadata (including `role_badge`, `purpose`, and `expected_services`), and builds a topology map. For `worker-01`, the telemetry metadata defaults to:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty)

The telemetry pipeline iterates over each node's `services.defined` list and extracts unit names or service names to populate `expected_services`. Since `worker-01` has no defined services, its expected services list remains empty.

## Deployment & Wiring

As a diskless node, `worker-01` is managed through the standard **Service Bringup SOP** documented in `homelab-iac/docs/runbooks/service-bringup-sop.md`. If a service is to be deployed here, the process is:

1. **Select the node** — `worker-01` is listed as a valid target alongside `orin` and `appliance`.
2. **Prepare directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — Use playbooks from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start service** — Enable and start using OpenRC (this node does not use systemd).
5. **Verify** — Health check, log review, and rollback if needed.
6. **Post-deployment hygiene** — Commit changes to `homelab-iac` and update the wiki.

Because the filesystem is ephemeral (overlayroot), any deployed service configuration must be re-applied on every boot via Ansible or a provisioning script. Persistent data must be stored externally—this is why the **future role** `seaweedfs-volume` is planned, which would provide network-attached distributed storage.

## Drift Status

Per `profile_infra.yaml`, the node's drift status is **none**:

- **Defined:** active
- **Detected:** active
- **Future:** active

There is no divergence between operator intent and machine reality. The node is healthy and aligned with its declared configuration.

## Summary

`worker-01` is a minimal, stateless Raspberry Pi 4 node. It serves as a clean-slate execution target in the homelab—useful for ephemeral tasks, testing, or future distributed storage workloads. Its diskless Alpine configuration with OpenRC init and overlayroot filesystem ensures every boot starts from a known-good state with zero accumulated cruft.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **NIC** | Network Interface Controller | The physical network hardware (eth0) that connects `worker-01` to the homelab LAN at 1 Gb/s. |
| **MAC** | Media Access Control | The unique hardware address (`dc:a6:32:4e:56:be`) used for local network identification and DHCP reservations. |
| **SOP** | Standard Operating Procedure | The documented step-by-step process for safely bringing up new services on any homelab node. |
| **RAM** | Random Access Memory | The volatile memory where overlayroot mounts the root filesystem—enabling the diskless, ephemeral design. |
| **IaC** | Infrastructure as Code | The `homelab-iac` repository and Ansible playbooks that declaratively manage all node configurations, including `worker-01`. |
| **Drift** | Configuration Drift | The difference between what the operator *defined* and what the machine *actually* has. `worker-01` shows zero drift—perfect alignment. |
| **Overlayroot** | (overlay filesystem root) | A Linux mechanism that layers a writable RAM-based overlay on top of a read-only base filesystem. All writes vanish on reboot, making the node stateless. |
| **OpenRC** | Open Run Control | A dependency-based init system used by Alpine Linux (as opposed to systemd). Services are managed via `/etc/init.d/` scripts and `rc-service` commands. |
| **Gb/s** | Gigabits per second | The network link speed (1000 Mb/s = 1 Gb/s) on eth0, providing fast LAN connectivity for task distribution. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:07 AM EST.*
