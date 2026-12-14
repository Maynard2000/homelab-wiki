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

All endpoint values are resolved at runtime from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in intent and confirmed `running` in detection, with no drift.

No other services are defined, detected, or planned for this node. Its service footprint is intentionally minimal; heavier workloads (LLM inference, vector databases, RAG pipelines) are assigned to the inference nodes.

### Loaded Models

```
loaded_models: []
```

The empty model list is by design. `ai-master` is not an inference node. For reference, the inference workloads live on:

- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` via `llama-server` (GTX 1080 Ti)
- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` via `llama-server` (Jetson AGX Orin)

## Deployment & Wiring

### Systemd Unit

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts on boot. The unit is defined in the Ansible-managed service inventory and deployed via playbooks from the IaC repository at `~/homelab-iac`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued to the rest of the fleet. The IaC repository (`~/homelab-iac`) contains:

- **`profile_infra.yaml`** — the declarative infrastructure profile defining all nodes, roles, services, and drift state
- **`inventory.json`** — the live inventory source providing IP addresses, RAM, OS details, and other runtime-resolved values
- **`ARCHITECTURE.md`** — high-level architecture documentation

The `profile_infra.yaml` uses a three-state model for every node:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent (authoritative) |
| `detected` | Machine-observed reality (read-only) |
| `future` | Planned work (excluded from drift) |

Drift is calculated by comparing `defined` against `detected`. For `ai-master`, drift is **none** — the node is exactly as intended.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the only application-level port. SSH access uses the port defined in inventory.

### Network Position

`ai-master` is a registered, reachable node on the homelab network. It communicates with other nodes via SSH for Ansible orchestration and serves the Raphael web UI on port `8090` for operator access.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | **Infrastructure as Code** — managing infrastructure through declarative, version-controlled configuration files rather than manual setup. |
| **SSH** | **Secure Shell** — encrypted protocol for remote terminal access and command execution. |
| **FQDN** | **Fully Qualified Domain Name** — the complete domain name resolving to a specific host (e.g., `ai-master.home.lan`). |
| **Drift** | The difference between *defined* intent and *detected* reality. Zero drift means the node matches its specification exactly. |
| **Systemd** | The init system and service manager for most modern Linux distributions. Manages unit files that define how services start, stop, and restart. |
| **GPU** | **Graphics Processing Unit** — a hardware accelerator optimized for parallel computation, commonly used for AI inference. |
| **LLM** | **Large Language Model** — a machine learning model trained on text data, capable of generating and reasoning about language. |
| **RAG** | **Retrieval-Augmented Generation** — an architecture combining a vector database with an LLM to ground responses in specific knowledge. |
| **Orchestrator** | A node or tool that automates the configuration and management of other machines — in this case, via Ansible playbooks. |
| **Control Plane** | The management layer of a system that directs and coordinates other components, as opposed to the data plane which handles actual workloads. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The structured record of all managed nodes, their addresses, hardware specs, and roles — here, `inventory.json`. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:47 AM EST.*
