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
| `worker-01` (`192.168.1.196`) | via inventory | via inventory |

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

- **Defined:** `[]`
- **Detected:** `[]`
- **Future:** `[]`

This is by design. As a diskless worker, `worker-01` does not run persistent daemons. Any workloads it executes are ephemeral—spun up, run, and torn down. The telemetry layer (`lab-runner/telemetry_payload.py`) still tracks it, assigning a default role badge of `WORKER` with the purpose string `"Cluster node."` and an empty `expected_services` list.

## Deployment & Wiring

### How It's Managed

Even though `worker-01` runs no services, it is fully integrated into the homelab's IaC (Infrastructure as Code) pipeline:

1. **Inventory registration:** The node is registered in `homelab-iac/inventory.json` with `registered: true`. Its endpoint address, SSH port, and FQDN resolve through inventory variables (`${INVENTORY.worker-01.*}`).
2. **Profile tracking:** `profile_infra.yaml` tracks the node's defined, detected, and future roles and services. The `drift` field is `none`, meaning the machine's observed state matches operator intent.
3. **Telemetry:** The `lab-runner` telemetry system probes the node and records hardware specs (CPU cores, NIC speed, MAC address). The probe timestamp in `worker-01.yaml` is `2026-12-06T08:51:43Z`.
4. **Service bringup SOP:** If a service is ever deployed here, the standard runbook (`service-bringup-sop.md`) applies: create a directory under `/opt/<service>`, deploy via Ansible playbooks, start with OpenRC (since this is Alpine, not systemd), and verify health.

### Data Flow

```
homelab-iac (Ansible + inventory)
  └─► worker-01 (SSH, ephemeral tasks)
        └─► overlayroot (RAM-based rootfs, wiped on reboot)
```

The node pulls configuration from the `homelab-iac` repo via Ansible. Because the root filesystem is ephemeral, any persistent state (logs, data, configs) must be written to external storage or handled by the orchestrating node.

### Status

| Field | Value |
|---|---|
| Defined status | active |
| Detected status | active |
| Drift | none |
| Loaded models | none |

The node is healthy and aligned with its declared intent. No models are loaded—consistent with its role as a lightweight worker rather than an inference node.

## Key Takeaways

- `worker-01` is a **zero-service, zero-persistence** node by design.
- It exists for **ephemeral, sandboxed task execution** where a clean slate on every reboot is a feature, not a bug.
- It is fully tracked in IaC, telemetry, and drift detection despite running no daemons.
- The future `seaweedfs-volume` role would give it a distributed storage function, but this has not been deployed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab—including `worker-01`—is declared in YAML/Ansible files in `homelab-iac`. No manual config. |
| **FQDN** | Fully Qualified Domain Name | Used in inventory to resolve the node's canonical hostname on the network. |
| **NIC** | Network Interface Card | `worker-01`'s NIC (bcmgenet driver) provides its 1 Gb/s Ethernet connectivity. |
| **RAM** | Random-Access Memory | The overlayroot filesystem lives entirely in RAM—this is what makes the node diskless and stateless. |
| **SOP** | Standard Operating Procedure | The service bringup SOP defines how any new service would be deployed to this node if needed. |
| **YAML** | YAML Ain't Markup Language | The format used for `profile_infra.yaml`, `worker-01.yaml`, and all inventory/profile definitions. |
| **SSH** | Secure Shell | The protocol used to remotely manage and execute tasks on `worker-01`. |
| **MAC** | Media Access Control | The hardware address (`dc:a6:32:4e:56:be`) uniquely identifies the node on the local network. |
| **Drift** | Configuration Drift | The difference between what's declared (defined) and what's observed (detected). `worker-01` has zero drift. |
| **OpenRC** | Open Run Control | Alpine Linux's init system (as opposed to systemd). Any future service on this node would use OpenRC units. |
| **GPU** | Graphics Processing Unit | Not present on `worker-01`—this node handles no AI/ML inference workloads. |
| **PCI** | Peripheral Component Interconnect | No PCI devices detected, consistent with the Pi 4's integrated SoC design. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:38 PM EST.*
