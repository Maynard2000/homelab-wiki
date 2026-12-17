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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined, detected, or planned for this node.

### Loaded Models

```
loaded_models: []
```

The empty model list is intentional. `ai-master` is not an inference node. Model serving is handled by:

- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` (GTX 1080 Ti)
- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (Jetson AGX Orin)

## Deployment & Wiring

### Systemd Unit

The `raphael-web.service` unit is managed by the system init system (resolved from `${INVENTORY.ai-master.init}`). It is configured as `enabled`, meaning it starts on boot. The service binds to port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest, using a three-state model:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent (authoritative) |
| `detected` | Machine-observed reality (read-only) |
| `future` | Planned work (excluded from drift) |

Drift is calculated by comparing `defined` against `detected`. For `ai-master`, drift is **none** — the node is fully converged.

### Network Exposure

The only exposed port is `8090` for the Raphael web UI. SSH access uses the port defined in `${INVENTORY.ai-master.ssh_port}`. No other inbound ports are documented for this node.

### Inventory Snapshot

The current inventory snapshot timestamp is `2026-12-03T13:50:21Z`. The schema version is `1.0`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `host.lan`) that uniquely identifies a node on the network. |
| **Drift** | The difference between *defined* intent and *detected* reality. Zero drift means the node matches its declared configuration exactly. |
| **Defined / Detected / Future** | The three-state model used in `profile_infra.yaml`: *defined* is what the operator wants, *detected* is what the machine actually reports, and *future* is planned but not yet implemented. |
| **Control Plane** | The management layer of a system — the node responsible for orchestrating, configuring, and monitoring other nodes rather than doing direct workload computation. |
| **Ansible Orchestrator** | The node that runs Ansible playbooks to configure and manage other machines across the fleet. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. `ai-master` has none. |
| **RAM** | Random Access Memory — the system's working memory, resolved dynamically from inventory. |
| **Systemd** | The init system and service manager used on most modern Linux distributions; manages unit files like `raphael-web.service`. |
| **Unit** | A systemd unit file that defines how a service starts, stops, and behaves (e.g., `raphael-web.service`). |
| **Schema Version** | The version of the data format used in `profile_infra.yaml` (currently `1.0`), ensuring backward-compatible parsing. |
| **Variable Interpolation** | The `${INVENTORY.node.field}` pattern that resolves values at runtime from `inventory.json`, keeping hardware-specific details out of the declarative manifest. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:50 AM EST.*
