# Node Deep-Dive: `worker-01`

## Overview

`worker-01` is a Raspberry Pi 4 Model B (Rev 1.1) running a diskless Alpine Linux configuration in the homelab. It was renamed from `pi4-worker-01` to `worker-01` across telemetry metadata, triage, and inventory (commit `da25942`). The node carries the role **diskless-alpine-worker** and is designed to run stateless workloads via an immutable overlayroot filesystem, with a verified `reset_sandbox` tool for clean-slate recovery.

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

Currently, **no services are defined or detected** on `worker-01`. The node's service lists in `profile_infra.yaml` are empty across all three state categories:

- **Defined:** `[]` — no operator-authored service intent
- **Detected:** `[]` — no machine-observed running services
- **Future:** `[]` — no planned services beyond the `seaweedfs-volume` role

This is by design. As a diskless worker, `worker-01` does not host persistent daemons. Workloads are pushed to it on demand and torn down afterward.

## Deployment & Wiring

### How It's Managed

`worker-01` is registered in the `homelab-iac` inventory and tracked via `profile_infra.yaml`. Its endpoint configuration uses inventory variable interpolation:

- `address`: `${INVENTORY.worker-01.ip}`
- `ssh_port`: `${INVENTORY.worker-01.ssh_port}`
- `fqdn`: `${INVENTORY.worker-01.fqdn}`

This means no service configs or playbooks hardcode its IP—everything resolves through the central inventory.

### Telemetry Integration

The `lab-runner/telemetry_payload.py` module collects telemetry from all registered nodes. For `worker-01`, the default metadata assigns:

- `role_badge`: `WORKER`
- `purpose`: `Cluster node.`
- `expected_services`: `[]` (empty, since no services are defined)

The telemetry collector iterates over each node's `services.defined` list and appends any unit names to `expected_services`. Since `worker-01` has an empty defined list, its expected services remain empty—no drift alerts will fire for missing services.

### Service Bringup SOP (If Needed)

Per the `service-bringup-sop.md` runbook, if a service is ever deployed to `worker-01`:

1. **Select node** — `worker-01` is already in the inventory
2. **Prepare directory** — create `/opt/<service>` on the node
3. **Deploy** — use an Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`)
4. **Start** — enable via OpenRC (this node uses OpenRC, not systemd)
5. **Verify** — health check, review logs, rollback if needed
6. **Commit** — update `homelab-iac` repo and wiki

### State Semantics

The homelab uses a three-state model for tracking node configuration:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

For `worker-01`, all three states show `active` with `drift: none`, meaning the node's observed state matches its defined intent perfectly. The `loaded_models` list is empty—no LLM models are loaded on this node.

## Comparison with Other Nodes

Unlike `agx-orin` (which runs Qdrant, Raphael-RAG, and llama-server) or `maynard-Z170N-Gaming-5` (which runs llama-server with qwen2.5-coder-7b), `worker-01` is a pure compute endpoint with no persistent service footprint. Its value lies in its ephemeral nature—guaranteed clean state on every boot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab, including `worker-01`, is defined in `homelab-iac` using YAML inventories and Ansible playbooks. No manual config. |
| **SOP** | Standard Operating Procedure | The service bringup SOP ensures consistent, repeatable deployments across all nodes. |
| **NIC** | Network Interface Card | `worker-01`'s NIC (bcmgenet driver) provides its 1000 Mb/s Ethernet connection. |
| **RAM** | Random Access Memory | The overlayroot filesystem runs entirely in RAM, making the node stateless. |
| **LLM** | Large Language Model | Other nodes host LLM inference; `worker-01` has none (`loaded_models: []`). |
| **SSH** | Secure Shell | Remote access to `worker-01` is via SSH, with the port resolved from inventory variables. |
| **FQDN** | Fully Qualified Domain Name | Each node's FQDN is resolved via inventory, enabling DNS-based service discovery. |
| **Drift** | Configuration Drift | When detected state diverges from defined state. `worker-01` shows `drift: none`. |
| **OpenRC** | Open Run Command | The init system used by Alpine Linux (as opposed to systemd on other nodes). |
| **Ansible** | Ansible (automation tool) | Playbooks in `~/homelab-iac/playbooks/` handle deployment to nodes like `worker-01`. |
| **Telemetry** | Remote measurement data | `telemetry_payload.py` collects hardware/service status from all nodes for monitoring. |
| **Overlayroot** | RAM-based filesystem overlay | The mechanism that makes `worker-01` stateless—writes vanish on reboot. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:35 AM EST.*
