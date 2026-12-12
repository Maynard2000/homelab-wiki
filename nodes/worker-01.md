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

Currently, **no services are defined or detected** on `worker-01`. The node's service lists in both `profile_infra.yaml` and `worker-01.yaml` show empty arrays for `defined`, `detected`, and `future`.

This is by design. As a diskless worker, `worker-01` does not host persistent services. Instead, it is available for:

- **Task execution** via Ansible playbooks pushed from the control node
- **Sandboxed workloads** where state isolation matters more than uptime
- **Ephemeral compute** that spins up, runs a job, and resets on reboot

## Deployment & Wiring

### How It's Managed

`worker-01` is registered in the `homelab-iac` inventory and tracked in `profile_infra.yaml` under the `worker-01` key. Its endpoint configuration uses inventory variable interpolation:

```yaml
endpoint:
  address: ${INVENTORY.worker-01.ip}
  ssh_port: ${INVENTORY.worker-01.ssh_port}
  fqdn: ${INVENTORY.worker-01.fqdn}
```

This means no IPs or ports are hardcoded—everything resolves through the central inventory file.

### Service Bringup (If Needed)

Per the **Service Bringup Standard Operating Procedure** (`homelab-iac/docs/runbooks/service-bringup-sop.md`), if a service were to be deployed on `worker-01`:

1. **Select Node:** Confirm `worker-01` is the target (role: `diskless-alpine-worker`)
2. **Prepare Directory:** Create the service directory on the node (e.g., `/opt/<service>`)
3. **Deploy Service:** Use Ansible playbooks to deploy the service (e.g., `~/homelab-iac/playbooks/<service>.yml`)
4. **Start Service:** Ensure the service is started and enabled using **OpenRC** (Alpine's init system, not systemd)
5. **Verify Service:** Check the service status and logs to ensure it is running correctly

### Telemetry Integration

The `lab-runner/telemetry_payload.py` script collects telemetry from all registered nodes, including `worker-01`. The script:

- Reads node metadata from the inventory JSON
- Merges expected services from `profile_infra.yaml`
- Builds a topology JSON for monitoring and drift detection

Since `worker-01` has no defined services, its telemetry will show an empty `expected_services` list.

### State Semantics

The homelab uses three state categories for drift detection:

- **defined:** Operator-authored intent; authoritative
- **detected:** Machine-observed reality; read-only, refreshed by discovery
- **future:** Planned work; excluded from drift calculations

For `worker-01`, all three categories are currently empty for services, and the status shows `drift: none`—meaning the node is in its expected state.

## Future Plans

The `future` role `seaweedfs-volume` is planned but not yet deployed. When activated, this would likely involve:

- Adding a SeaweedFS volume server service
- Configuring persistent storage (possibly via network-attached storage, since the root filesystem is ephemeral)
- Updating `profile_infra.yaml` and inventory with the new service definition

## Summary

`worker-01` is a minimal, stateless Raspberry Pi 4 node designed for disposable workloads. It runs Alpine Linux with OpenRC init and uses overlayroot for RAM-based filesystem isolation. Currently, no services are deployed or detected on this node. It is fully integrated into the homelab's IaC (Infrastructure as Code) management via Ansible and inventory-driven configuration, ready to accept workloads as needed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA/Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The homelab uses Ansible playbooks and YAML inventories to define node state declaratively. `worker-01` is managed entirely through `homelab-iac`. |
| **RAM** | Random Access Memory | `worker-01`'s root filesystem lives in RAM via overlayroot, making it fast but ephemeral. |
| **NIC** | Network Interface Card | The `bcmgenet` driver manages the Pi 4's Ethernet NIC (eth0). |
| **MAC** | Media Access Control | The MAC address `dc:a6:32:4e:56:be` uniquely identifies `worker-01` on the network. |
| **SSH** | Secure Shell | Remote access to `worker-01` is via SSH, with the port resolved through inventory variables. |
| **IaC** | Infrastructure as Code | All node configs use variable interpolation (e.g., `${INVENTORY.worker-01.ip}`) to avoid hardcoding. |
| **SOP** | Standard Operating Procedure | The service bringup SOP defines the exact steps to deploy services on any node, including `worker-01`. |
| **YAML** | YAML Ain't Markup Language | Node definitions, profiles, and inventories are all written in YAML for human readability. |
| **JSON** | JavaScript Object Notation | Telemetry and inventory data are serialized as JSON for machine processing. |
| **OpenRC** | Open RunC | Alpine Linux's init system (not systemd). Services are managed via OpenRC scripts. |
| **Drift** | Configuration Drift | The difference between `defined` (intent) and `detected` (reality). `worker-01` shows `drift: none`. |
| **SeaweedFS** | Seaweed File System | A distributed file system planned as a future role for `worker-01` (not yet deployed). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:08 PM EST.*
