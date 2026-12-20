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

All endpoint values resolve at render time from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, reinforcing its role as a lightweight control plane rather than a workload host.

### Loaded Models

```
loaded_models: []
```

No LLM or inference models are loaded. This is by design — `ai-master` orchestrates, it does not compute.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-state model:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

### Systemd Unit

The `raphael-web.service` unit is enabled and running on port `8090`. As the sole service, it is managed via standard systemd lifecycle commands. No additional units, timers, or cron jobs are defined for this node in the current profile.

### Network & Ports

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the only application-level port. SSH access is managed via the configured SSH port from inventory. No firewall rules, reverse proxies, or additional listeners are defined in the current profile.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 (running) | none |

Zero drift across all dimensions. The node is fully aligned with its declared intent.

### Relationship to Other Nodes

`ai-master` does not directly serve inference traffic. Instead, it orchestrates the fleet:

- **`agx-orin`** — Tier-2 deep strategist / edge AI worker (currently unreachable, drift present)
- **`maynard-Z170N-Gaming-5`** — Tier-1 fast tactician / bare-metal inference (active, running `qwen2.5-coder-7b`)
- **`pihole`** — DNS management node
- **`orin-nano`** — Registered edge node

The control plane pushes configuration to these nodes via Ansible; they report back their detected state for drift analysis.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuration management, application deployment, and orchestration. Uses YAML-based playbooks to drive changes across multiple machines. |
| **Control Plane** | The management layer of a system — the node responsible for directing, configuring, and monitoring other nodes rather than running primary workloads itself. |
| **Drift** | The difference between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). Zero drift means intent and reality are aligned. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.homelab.local`), including both hostname and domain. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI/ML inference workloads. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files (like YAML) rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate, summarize, and reason about language (e.g., Qwen, Llama). |
| **Orchestrator** | A system or node that coordinates and automates the deployment, configuration, and lifecycle of services across a fleet of machines. |
| **Playbook** | An Ansible concept — a YAML file containing a list of tasks/roles to execute on target hosts. The unit of automation work. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where a model's responses are grounded in retrieved documents from a vector database, improving accuracy and reducing hallucination. |
| **SSH** | Secure Shell — a cryptographic network protocol for securely accessing and managing remote machines over an unsecured network. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Manages system services (units), their startup order, and lifecycle. |
| **Unit** | In systemd, a unit is a file that defines a service, timer, mount, or other system resource. `raphael-web.service` is a service unit. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. Distinguishes `ai-master` from ARM-based nodes like the Jetson AGX Orin. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:23 AM EST.*
