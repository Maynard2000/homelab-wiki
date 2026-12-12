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

Currently, **no services are defined or detected** on `worker-01`. The node's service lists in both `profile_infra.yaml` and `worker-01.yaml` show empty arrays for `defined`, `detected`, and `future`. The node is registered and active in inventory but operates as a bare worker node without persistent service daemons.

## Deployment & Wiring

### How It Fits in the IaC Pipeline

`worker-01` is registered in `~/homelab-iac/inventory.json` and referenced via variable interpolation (`${INVENTORY.worker-01.*}`) in `profile_infra.yaml`. This means:

- **No hardcoded values** — all endpoints, ports, and specs resolve through inventory variables.
- **Drift detection** — the `status.drift` field is `none`, meaning defined intent matches detected reality.
- **Telemetry** — the `lab-runner/telemetry_payload.py` script reads inventory JSON, merges node metadata, and collects telemetry. For `worker-01`, the default metadata applies: `role_badge: "WORKER"`, `purpose: "Cluster node."`, and `expected_services: []`.

### Service Bringup (When Needed)

Per the Service Bringup SOP (`homelab-iac/docs/runbooks/service-bringup-sop.md`), deploying a service to `worker-01` would follow these steps:

1. **Select node** — `worker-01` is already in the inventory.
2. **Prepare directory** — create `/opt/<service>` on the node.
3. **Deploy via Ansible** — use playbooks from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start service** — enable via OpenRC (Alpine's init system, not systemd).
5. **Verify** — health check, review logs, rollback if needed.
6. **Post-deployment** — commit to `homelab-iac`, update wiki.

### Init System Note

Unlike most homelab nodes running systemd, `worker-01` uses **OpenRC** (Alpine Linux's default init system). Any future service units must use OpenRC `.conf` init scripts or OpenRC-compatible service definitions rather than systemd `.service` units.

### Planned Future: SeaweedFS Volume

The `future` role `seaweedfs-volume` indicates a planned deployment of SeaweedFS (a distributed object store) on this node. This would give the homelab a lightweight, S3-compatible storage backend. Currently, no services, ports, or units are defined for this role.

## Current State Summary

| Aspect | Status |
|---|---|
| Registered | ✅ Yes |
| Active | ✅ Yes |
| Drift | None |
| Services | None defined/detected |
| Loaded Models | None |
| Future Plans | `seaweedfs-volume` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab (including `worker-01`) is managed declaratively via YAML inventories and Ansible playbooks in `homelab-iac`. No manual node configuration. |
| **SOP** | Standard Operating Procedure | The documented runbook for bringing up services on any node, including `worker-01`. |
| **NIC** | Network Interface Card | `worker-01`'s eth0 with the `bcmgenet` driver provides its 1 Gb/s network connectivity. |
| **RAM** | Random Access Memory | Central to the diskless design — the overlayroot filesystem runs entirely in RAM, making all writes ephemeral. |
| **S3** | Simple Storage Service (AWS API) | SeaweedFS (the planned future role) provides an S3-compatible object store, enabling standard tooling to interact with homelab storage. |
| **YAML** | YAML Ain't Markup Language | The format used for all inventory files (`worker-01.yaml`, `profile_infra.yaml`) and Ansible configurations. |
| **Drift** | Configuration Drift | The difference between *defined* intent (what should be) and *detected* reality (what is). `worker-01` shows `drift: none` — perfect alignment. |
| **OpenRC** | Open Run Command | Alpine Linux's init system, replacing systemd. Service management uses `rc-service` and `rc-update` instead of `systemctl`. |
| **MAC** | Media Access Control | The hardware address `dc:a6:32:4e:56:be` uniquely identifies `worker-01` on the local network, used for DHCP reservations and inventory tracking. |
| **Ansible** | (proper name) | The automation engine used to deploy and configure services across all homelab nodes via playbooks. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:23 PM EST.*
