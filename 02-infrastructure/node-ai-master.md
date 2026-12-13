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
| State | enabled (defined) / running (detected) |

This is the operator-facing web dashboard for the Raphael homelab system. It is managed as a systemd unit (`raphael-web.service`) and is set to `enabled`, meaning it starts automatically on boot.

### Inventory & Endpoint

The node's network identity is resolved from `inventory.json`:

| Property | Source Variable |
|---|---|
| IP address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All endpoint values are dynamically interpolated — no hardcoded addresses exist in `profile_infra.yaml`. This keeps the infrastructure profile portable and avoids drift between inventory and documentation.

### State Semantics

`ai-master` follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `ai-master`, all three states are aligned: `defined: active`, `detected: active`, `future: active`, with `drift: none`. No future roles or services are planned.

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| SSH | `sshd` (standard) | SSH |

Port 8090 is the only application-level port. SSH access is managed via the standard `ssh_port` from inventory.

### Systemd

The service runs as `raphael-web.service`. It is defined with `state: enabled`, ensuring it survives reboots without manual intervention. The detected state confirms it is currently `running` on port 8090.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are executed against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with the inventory source at `~/homelab-iac/inventory.json`. The infrastructure profile (`profile_infra.yaml`) references this inventory for all variable interpolation.

The node's role as orchestrator means it holds SSH keys and Ansible configuration needed to reach all other registered nodes: `agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, and `pihole`.

### Drift Monitoring

The homelab's drift detection compares `defined` vs. `detected` states across roles, services, and overall status. For `ai-master`, drift is **none** — the node is operating exactly as intended. This is verified by the discovery process that populates the `detected` fields in `profile_infra.yaml`.

### Relationship to Other Nodes

`ai-master` does not run inference workloads. It delegates all model serving to:

- **`agx-orin`** — runs `llama-server` (port 8080) with `Qwen4-35B-A3B-UD-IQ4_XS`, plus `qdrant` (port 6333) and `raphael-rag` (port 8002).
- **`maynard-Z170N-Gaming-5`** — runs `llama-server` (port 8080) with `qwen2.5-coder-7b`.

The control plane coordinates these nodes but does not participate in inference routing or model loading itself.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.home.lan`). |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **HTTP** | HyperText Transfer Protocol — the foundation of data communication on the web. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages how services start, stop, and restart. |
| **Ansible** | An open-source automation tool that configures and manages remote machines using YAML-based playbooks, without requiring agents on target nodes. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a system. Zero drift means everything matches intent. |
| **Control plane** | The management layer that orchestrates, configures, and monitors other nodes — as opposed to the data plane, which handles actual workloads. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and lifecycle of services across multiple machines. |
| **Inference** | The process of running a trained AI model to produce outputs (e.g., text generation, classification). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |
| **Inventory** | In Ansible terms, a structured list of target machines and their connection details (IP, SSH port, credentials). |
| **Variable interpolation** | Replacing placeholders like `${INVENTORY.ai-master.ip}` with actual values at runtime, keeping configs portable. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a model retrieves relevant documents before generating a response, improving accuracy. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:54 PM EST.*
