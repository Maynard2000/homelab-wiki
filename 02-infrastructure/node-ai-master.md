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

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, reinforcing its role as a lightweight control plane rather than a workload host.

### Model Workloads

`loaded_models: []` — no models are loaded. This node does not participate in inference. For comparison:

| Node | Model | Port |
|---|---|---|
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | `8080` |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS` | `8080` |

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible orchestrator for the entire fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node push configuration to all registered fleet members.

The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative state document. It uses a three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

Drift is computed by comparing `defined` against `detected`. The `future` state is explicitly excluded so planned-but-not-yet-deployed work does not create false drift signals.

### Service Management

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) on port `8090`. It is set to `enabled` (starts on boot) and confirmed `running` in the detected state. No additional services, reverse proxies, or container workloads are defined for this node.

### Inventory Snapshot

The current inventory snapshot is dated `2026-12-03T13:50:21Z`. All variable interpolations (`${INVENTORY.ai-master.*}`) resolve against this snapshot at playbook execution time.

### Drift Status

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 (running) | none |

Zero drift across all dimensions. The node is fully converged.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled files rather than manual configuration |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`) |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference |
| **RAM** | Random Access Memory — volatile memory used by the CPU for active processes |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **YAML** | YAML Ain't Markup Language — a human-readable data serialization format used for configuration files |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`); drift signals that a system has diverged from its desired state |
| **Control plane** | The management layer that orchestrates and configures other systems, as opposed to running user-facing workloads |
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and deploy systems over SSH |
| **Systemd** | The init system and service manager for most modern Linux distributions; manages units (services, timers, mounts) |
| **Orchestrator** | A system or role that coordinates and automates actions across multiple machines |
| **Inventory** | The structured record of all known nodes, their endpoints, hardware, roles, and services — stored in `inventory.json` |
| **Schema version** | A version tag on a configuration file ensuring parsers and tools interpret the structure correctly |
| **Variable interpolation** | Substituting placeholders like `${INVENTORY.ai-master.ip}` with real values from a data source at runtime |
| **Raphael** | The homelab's operator-facing web dashboard and AI assistant interface, served here on port `8090` |

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:53 AM EST.*
