# Compute Node: ai-master

## Purpose & Architecture

`ai-master` is the **control plane and Ansible orchestrator** for the homelab. It is a standard x86_64 machine with no GPU accelerator, serving as the central management node that drives configuration, deployment, and service lifecycle across the rest of the fleet. Its sole defined service is `raphael-web`, the web interface layer, running on port 8090.

Unlike the AI inference nodes (`agx-orin`, `maynard-Z170N-Gaming-5`), `ai-master` carries no model workloads. Its `loaded_models` list is empty. This is intentional: the node's role is orchestration, not computation. It issues playbooks, manages inventory state, and hosts the Raphael web UI that provides the operator-facing dashboard.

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

Hardware model, RAM, OS, init system, and Docker availability are resolved dynamically from `inventory.json` via variable interpolation in `profile_infra.yaml`. The node has no dedicated GPU — all inference work is offloaded to `agx-orin` (Jetson AGX Orin) and `maynard-Z170N-Gaming-5` (GTX 1080 Ti).

### Service: raphael-web

The single service on this node:

| Property | Value |
|---|---|
| Name | `raphael-web` |
| Port | `8090` |
| Unit | `raphael-web.service` |
| State | enabled / running |

`raphael-web` is the operator-facing web dashboard for the homelab. It is defined as `enabled` (systemd will start it on boot) and detected as `running` (confirmed live). No future services are planned for this node.

### Endpoint & Connectivity

| Property | Value |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

The node is registered (`registered: true`) and reachable via SSH. As the Ansible orchestrator, it initiates connections outward to other fleet nodes rather than accepting inbound management traffic.

### State Semantics

The node follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `ai-master`, all three states report `active`, and drift is `none`. The `future` array for roles and services is empty, meaning no changes are queued.

## Deployment & Wiring

### Systemd Unit

`raphael-web` runs as a systemd service (`raphael-web.service`). The unit is set to `enabled`, ensuring it starts automatically on boot. The init system is resolved dynamically from inventory (`${INVENTORY.ai-master.init}`), which in a modern Linux deployment corresponds to systemd.

### Port Map

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (HTTP) |
| SSH | sshd | Inbound (management) |

Port 8090 is the only application-level port. SSH access is used for Ansible orchestration and operator login.

### Ansible Orchestration Role

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are executed against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. All node endpoints, hardware specs, and service definitions are resolved through variable interpolation from this inventory file into `profile_infra.yaml`.

This means `ai-master` holds the authoritative copy of the infrastructure-as-code state. Changes to the fleet's desired configuration are authored here, then propagated via Ansible playbooks to target nodes like `agx-orin`, `maynard-Z170N-Gaming-5`, and `orin-nano`.

### Fleet Context

| Node | Role | GPU |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |

`ai-master` does not run inference models. It delegates all LLM and RAG workloads to the inference nodes and focuses exclusively on management, configuration, and the web UI.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. |
| **Control plane** | The node responsible for managing and coordinating other nodes, rather than running workloads itself. |
| **Drift** | A mismatch between the operator-defined desired state and the machine-detected actual state. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on text data to generate and understand language. |
| **Orchestrator** | The component or node that initiates and coordinates automated tasks across a fleet. |
| **RAG** | Retrieval-Augmented Generation — a technique combining LLMs with external knowledge retrieval for better accuracy. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files for services. |
| **Unit** | In systemd, a unit file defines a service, mount, timer, or other system resource. |
| **x86_64** | The 64-bit CPU architecture used by most Intel and AMD desktop/server processors. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:13 PM EST.*
