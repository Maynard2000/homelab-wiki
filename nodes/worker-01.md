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

Currently, **no services are defined or detected** on `worker-01`. The node's service lists in `profile_infra.yaml` and the Node YAML both show empty arrays for `defined`, `detected`, and `future` services. This is by design: the node's role is to execute ephemeral tasks, not to host persistent daemons.

When services are eventually deployed (e.g., the planned `seaweedfs-volume` role), the standard bringup procedure from `service-bringup-sop.md` applies:

1. **Select node** — confirm `worker-01` is the target.
2. **Prepare directory** — create `/opt/<service>` on the node.
3. **Deploy via Ansible** — run the relevant playbook from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start & enable** — use OpenRC (not systemd) since this is Alpine Linux.
5. **Verify** — health check, review logs, rollback if needed.
6. **Post-deploy hygiene** — commit to `homelab-iac`, update wiki.

## Telemetry & Monitoring

The `telemetry_payload.py` script in `lab-runner` collects data from all registered nodes. For `worker-01`, the telemetry metadata defaults to:

- **Role badge:** `WORKER`
- **Purpose:** `Cluster node.`
- **Expected services:** `[]` (empty, matching the zero-service state)

The script merges defined services from `profile_infra.yaml` into the telemetry entry. Since `worker-01` has no defined services, no unit names are appended. The topology JSON is built from `INV_JSON` (the inventory snapshot) and refreshed on each telemetry run.

## State Semantics

The homelab uses a three-state model for all nodes:

- **Defined** — Operator-authored intent; authoritative.
- **Detected** — Machine-observed reality; read-only, refreshed by discovery.
- **Future** — Planned work; excluded from drift calculations.

For `worker-01`, all three states are `active` with **zero drift**, meaning the node's observed state matches its declared intent perfectly. The `loaded_models` list is empty—no LLM or inference workloads run here.

## How It Fits the Cluster

`worker-01` is a lightweight edge node in a cluster that includes:

- **`agx-orin`** — Tier-2 deep strategist running Qdrant, Raphael-RAG, and llama-server (Qwen4-35B MoE model)
- **`maynard-Z170N-Gaming-5`** — Tier-1 fast tactician running llama-server (qwen2.5-coder-7b)
- **`worker-01`** — Stateless worker, no persistent services

The Pi 4's limited CPU (4×1.5 GHz ARM) and lack of GPU make it unsuitable for inference workloads. Its value is as a clean-slate execution environment—spin up tasks, run them, reboot, and the filesystem resets. This is useful for CI-style jobs, sandboxed experiments, or any workload where you want guaranteed reproducibility without cleanup scripts.

## Deployment & Wiring

- **Init system:** OpenRC (Alpine Linux default, not systemd)
- **Configuration management:** Ansible playbooks in `~/homelab-iac/playbooks/`
- **Inventory:** All endpoints resolve via `~/homelab-iac/inventory.ini` variables—no hardcoded addresses
- **Profile:** `profile_infra.yaml` declares the node with `registered: true`, role `diskless-alpine-worker`, and empty service arrays
- **Probed:** Last hardware probe at `2026-12-06T08:51:43Z`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **MoE** | Mixture of Experts | The Qwen4-35B model on `agx-orin` uses MoE architecture—only a subset of parameters activate per token, enabling large models on constrained hardware. |
| **LLM** | Large Language Model | Inference workloads (llama-server) run on GPU-equipped nodes, not on `worker-01`. |
| **CI** | Continuous Integration | `worker-01`'s stateless nature makes it ideal for CI-style disposable task execution. |
| **NIC** | Network Interface Card | `worker-01` has one NIC (eth0) at 1 Gb/s via the bcmgenet driver. |
| **RAM** | Random Access Memory | Overlayroot uses RAM as the writable layer—reboots wipe all changes. |
| **GPU** | Graphics Processing Unit | Not present on `worker-01`; required for inference nodes like `agx-orin` and `maynard`. |
| **PCI** | Peripheral Component Interconnect | No PCI devices detected, consistent with the Pi 4's integrated design. |
| **FQDN** | Fully Qualified Domain Name | Resolved via inventory variables for each node. |
| **IaC** | Infrastructure as Code | The entire homelab (including `worker-01`) is managed via Ansible playbooks and YAML profiles in `homelab-iac`. |
| **SOP** | Standard Operating Procedure | The `service-bringup-sop.md` runbook defines the process for deploying services to any node. |
| **Drift** | Configuration Drift | The difference between defined (intent) and detected (reality) state. `worker-01` has zero drift. |
| **RAG** | Retrieval-Augmented Generation | Knowledge retrieval system running on `agx-orin` (Qdrant + Raphael-RAG), not on this node. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:26 PM EST.*
