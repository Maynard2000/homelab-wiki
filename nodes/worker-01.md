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

This is by design. As a diskless worker, `worker-01` does not run persistent daemons. Any workloads executed on this node are ephemeral and managed externally through Ansible playbooks or orchestration tooling.

## Deployment & Management

### Infrastructure as Code

`worker-01` is fully managed through the `homelab-iac` repository. Its configuration lives in:

- **Inventory:** `~/homelab-iac/inventory.ini` (IP, SSH port, FQDN)
- **Node YAML:** `worker-01.yaml` (hardware specs, probed telemetry)
- **Profile:** `profile_infra.yaml` (roles, services, status)

All endpoint variables use the `${INVENTORY.worker-01.*}` pattern, ensuring no hardcoded values leak into configs.

### Service Bringup SOP

If a service is ever deployed to `worker-01`, the standard operating procedure from `homelab-iac/docs/runbooks/service-bringup-sop.md` applies:

1. **Select Node:** Confirm `worker-01` is the target (role: `diskless-alpine-worker`).
2. **Prepare Directory:** Create the service directory (e.g., `/opt/<service>`).
3. **Deploy Service:** Use Ansible playbooks (e.g., `~/homelab-iac/playbooks/<service>.yml`).
4. **Start Service:** Enable via OpenRC (Alpine's init system, not systemd).
5. **Verify Service:** Check status and logs.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects telemetry from all registered nodes, including `worker-01`. It merges node metadata (role badge, purpose, expected services) and builds a topology JSON for monitoring. Since `worker-01` has no defined services, its `expected_services` list remains empty.

## Data Flow

```
[Ansible Control Node]
        |
        v (SSH)
[worker-01 @ 192.168.1.196]
        |
        v (ephemeral execution)
[Task completes → reboot wipes state]
```

No persistent data flows exist. Any output must be exfiltrated externally before reboot.

## Status & Drift

| Field | Value |
|---|---|
| Defined Status | active |
| Detected Status | active |
| Drift | none |
| Loaded Models | [] |

The node is healthy and matches its defined intent. No drift detected.

## Future Plans

The `future` role `seaweedfs-volume` suggests `worker-01` may eventually host a distributed storage volume. However, this conflicts with the diskless/ephemeral design—SeaweedFS volumes require persistent block storage. This future role may need re-evaluation or the node may need hardware changes (e.g., attaching an SSD).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA/Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | `worker-01` is fully defined in `homelab-iac`—no manual config. |
| **SOP** | Standard Operating Procedure | The service bringup SOP ensures consistent deployment if services are ever added. |
| **SSH** | Secure Shell | The only remote access method to `worker-01` (port from inventory). |
| **FQDN** | Fully Qualified Domain Name | Resolved via inventory variables, not hardcoded. |
| **NIC** | Network Interface Card | `eth0` with `bcmgenet` driver—standard Pi 4 Ethernet. |
| **RAM** | Random Access Memory | Overlayroot uses RAM as the root filesystem—hence stateless. |
| **GPU** | Graphics Processing Unit | None detected—consistent with Pi 4's lack of discrete GPU. |
| **PCI** | Peripheral Component Interconnect | No PCI devices—Pi uses SoC-integrated peripherals. |
| **SoC** | System on Chip | Pi 4's BCM2711—CPU, GPU, NIC all on one chip. |
| **JSON** | JavaScript Object Notation | Telemetry topology is built as JSON for monitoring. |
| **YAML** | YAML Ain't Markup Language | Node configs and profiles use YAML for human readability. |
| **MAC** | Media Access Control | Hardware address `dc:a6:32:4e:56:be`—unique identifier for DHCP/static assignment. |

**Key Concept: Overlayroot**  
Overlayroot is a Linux kernel feature that mounts a read-only root filesystem and layers a writable RAM-based overlay on top. All writes go to RAM and vanish on reboot. This is why `worker-01` is "diskless"—it doesn't need an SD card or SSD for the root filesystem, reducing failure points and enabling instant clean-slate recovery.

**Key Concept: Drift**  
In IaC, "drift" means the actual state of a node differs from its defined intent. `worker-01` has `drift: none`, meaning it matches its profile exactly.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:04 AM EST.*
