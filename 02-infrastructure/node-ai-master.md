# Compute Node: ai-master

## Purpose & Architecture

`ai-master` is the **control plane and Ansible orchestrator** for the homelab. It is a standard x86_64 machine with no GPU accelerator, serving as the central management node that drives configuration, deployment, and service lifecycle across the fleet. Its primary responsibilities are issuing playbooks, managing inventory state, and hosting the Raphael web UI for the operator-facing dashboard.

Unlike the AI inference nodes (`agx-orin`, `maynard-Z170N-Gaming-5`), `ai-master` carries no model workloads. Its `loaded_models` list is empty — its role is orchestration, not computation. All inference work is offloaded to the GPU-equipped nodes.

### Role Summary

| Role | Status | Notes |
|---|---|---|
| `control-plane` | defined & detected | Active |
| `ansible-orchestrator` | defined & detected | Active |
| future roles | none | No planned additions |

Drift status is **none** — defined intent matches detected reality across all dimensions (status, roles, services).

## Configuration & Components

### Hardware Profile

| Spec | Value |
|---|---|
| Architecture | `x86_64` |
| Accelerator | none |
| RAM | `${INVENTORY.ai-master.ram_gb}` |
| OS | `${INVENTORY.ai-master.os}` |
| Init system | `${INVENTORY.ai-master.init}` |
| Docker | `${INVENTORY.ai-master.docker}` |

Hardware model, RAM, OS, init system, and Docker availability are dynamically resolved from `inventory.json` via variable interpolation in `profile_infra.yaml`. The node has no dedicated GPU — all inference work is offloaded to `agx-orin` (Jetson AGX Orin) and `maynard-Z170N-Gaming-5` (GTX 1080 Ti).

### Endpoint

| Property | Value |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All endpoint values resolve at runtime from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. No other services are defined, detected, or planned for this node.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design — `ai-master` is an orchestration node, not an inference node.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. It hosts the `homelab-iac` repository at `~/homelab-iac` and uses `inventory.json` as the single source of truth for all node addresses, credentials, and hardware specs. Playbooks authored on this node drive configuration across the entire fleet.

The `profile_infra.yaml` file uses a three-state model for every node:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is **none** — the node is fully converged.

### systemd Units

The single service unit on this node is:

- **`raphael-web.service`** — manages the Raphael web UI on port `8090`. Declared `enabled` (starts on boot) and confirmed `running` at discovery time.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |

No other ports are defined or detected. SSH access uses the port specified in `${INVENTORY.ai-master.ssh_port}`.

### Fleet Position

`ai-master` sits at the top of the homelab hierarchy as the management brain. It does not participate in the inference tier. The inference workloads it orchestrates are distributed across:

| Node | Role | Accelerator |
|---|---|---|
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

Both inference nodes run `llama-server` on port `8080`, but `ai-master` itself runs zero model endpoints.

### Inventory Snapshot

The current inventory snapshot is dated `2026-12-03T13:50:21Z`. All variable interpolations (`${INVENTORY.ai-master.*}`) resolve against this snapshot at playbook execution time.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuration management and application deployment. Uses YAML-based playbooks to configure multiple machines over SSH. |
| **Control plane** | The management layer of a system that orchestrates and coordinates other nodes, as opposed to running workloads directly. |
| **Drift** | The difference between *defined* intent (what the operator wants) and *detected* reality (what the machine actually reports). Zero drift means full convergence. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **inventory.json** | The central file in `homelab-iac` that stores IP addresses, SSH ports, FQDNs, and hardware specs for every node. Referenced via `${INVENTORY.*}` variable interpolation. |
| **Orchestrator** | A system or role that automates the coordination, deployment, and lifecycle management of other systems or services. |
| **profile_infra.yaml** | The canonical YAML file in `homelab-iac` that declares each node's hardware, roles, services, and drift status using a three-state model (defined/detected/future). |
| **Raphael** | The operator-facing web UI for the homelab, served by `raphael-web.service` on port `8090` from `ai-master`. |
| **systemd** | The init system and service manager used by most modern Linux distributions. Manages services via unit files (e.g., `raphael-web.service`). |
| **x86_64** | The 64-bit CPU architecture used by most Intel and AMD desktop/server processors, as opposed to ARM-based architectures like `aarch64`. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:23 PM EST.*
