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

Currently, **no services are defined or detected** on `worker-01`. The node's service lists in `profile_infra.yaml` are empty:

```yaml
services:
  defined: []
  detected: []
  future: []
```

This is by design. As a diskless worker, `worker-01` does not host persistent daemons. Any workloads it runs are ephemeral—launched on demand, executed, and torn down. The telemetry layer (`lab-runner/telemetry_payload.py`) reflects this: the node's `expected_services` list is empty, and no unit names are tracked.

## Deployment & Wiring

### How the Node Is Managed

Even though `worker-01` runs no services, it is fully integrated into the homelab's Infrastructure as Code (IaC) pipeline:

- **Inventory registration:** The node is registered in `~/homelab-iac/inventory.json` with its IP, SSH port, and FQDN resolved via inventory variables (e.g., `${INVENTORY.worker-01.ip}`).
- **Profile tracking:** `profile_infra.yaml` tracks the node's defined, detected, and future roles and services. The `drift` field is `none`, meaning the machine's observed state matches operator intent.
- **Telemetry:** The `lab-runner` telemetry collector probes the node and records hardware specs (CPU cores, NIC speed, MAC address) into `worker-01.yaml`. The last probe was `2026-12-06T08:51:43Z`.

### Service Bringup (If Needed)

Per the **Service Bringup SOP** (`homelab-iac/docs/runbooks/service-bringup-sop.md`), if a service were ever deployed to `worker-01`, the process would be:

1. Select the node (`worker-01`) from inventory.
2. Create a service directory (e.g., `/opt/<service>`).
3. Deploy via Ansible playbooks (`~/homelab-iac/playbooks/<service>.yml`).
4. Start and enable using **OpenRC** (Alpine's init system, not systemd).
5. Verify health, review logs, and commit changes to `homelab-iac`.

### Data Flow

Since no services run locally, `worker-01` participates in the homelab primarily as a **compute endpoint**—reachable via SSH, addressable by hostname, and monitored by telemetry. Any workloads dispatched to it would communicate outward to other nodes (e.g., `agx-orin` for inference, `maynard-Z170N-Gaming-5` for fast tactical tasks) rather than serving inbound requests.

## Status Summary

| Field | Value |
|---|---|
| Registered | `true` |
| Status (defined) | `active` |
| Status (detected) | `active` |
| Drift | `none` |
| Loaded models | None |

The node is healthy, reachable, and aligned with its declared intent. No drift exists between what the operator expects and what the machine reports.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | `worker-01` is fully defined in `homelab-iac`—its config lives in Git, not on the node itself. |
| **SOP** | Standard Operating Procedure | The Service Bringup SOP defines how any service would be deployed to this node if needed. |
| **NIC** | Network Interface Card | The `bcmgenet` NIC at 1000 Mb/s is the node's only network path into the lab. |
| **FQDN** | Fully Qualified Domain Name | Resolved via inventory variables so the node is addressable by name, not just IP. |
| **SSH** | Secure Shell | The primary remote access method for managing this diskless node. |
| **RAM** | Random Access Memory | The overlayroot filesystem lives entirely in RAM—no writes persist across reboots. |
| **MAC** | Media Access Control | The hardware address (`dc:a6:32:4e:56:be`) used for DHCP lease and network identification. |
| **Drift** | Configuration Drift | The delta between defined intent and detected reality. `worker-01` has zero drift. |
| **GPU** | Graphics Processing Unit | Not present on this node—no GPU lines detected, consistent with a Pi 4 worker role. |
| **PCI** | Peripheral Component Interconnect | No PCI devices detected, confirming this is a minimal embedded board. |
| **Ansible** | Automation engine | Would be used to deploy any future service to this node via playbooks. |
| **OpenRC** | Alpine's init system | Unlike systemd-based nodes, `worker-01` uses OpenRC for service management. |
| **Telemetry** | Automated metric collection | The `lab-runner` probes this node to keep hardware and service state current in Git. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:51 AM EST.*
