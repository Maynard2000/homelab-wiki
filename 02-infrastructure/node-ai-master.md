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

[Drift](/glossary#drift) status is **none** — defined intent matches detected reality across all dimensions (status, roles, services).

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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable over SSH for Ansible playbook execution and serves the Raphael web UI on a dedicated port.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the operator-facing dashboard — the web UI through which the homelab owner interacts with the fleet. No other services are defined, detected, or planned for this node.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not host any LLM or inference workloads. Model serving is handled exclusively by:

- **`agx-orin`** — `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080`
- **`maynard-Z170N-Gaming-5`** — `qwen2.5-coder-7b` on port `8080`

## Deployment & Wiring

### Systemd Unit

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with state `enabled`, meaning it starts automatically on boot. The unit file is deployed via Ansible playbooks from the `~/homelab-iac` repository.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and contains:

- **`profile_infra.yaml`** — canonical node definitions, roles, services, and drift tracking
- **`inventory.json`** — live addresses, specs, and variable interpolation source
- **Playbooks** — configuration and deployment automation for the full fleet

The `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) reflects the last sync between defined intent and detected reality.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| `8090` | `raphael-web` | Operator dashboard UI |
| SSH | `sshd` | Ansible & admin access |

Port `8090` is the only application-level port. SSH access is used for Ansible orchestration and direct administrative tasks.

### Drift Monitoring

The `profile_infra.yaml` state semantics govern drift detection:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

For `ai-master`, all three dimensions align: status is `active` across defined, detected, and future states. No drift exists.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. |
| **Control Plane** | The management layer responsible for orchestrating and coordinating other nodes, as opposed to running workloads directly. |
| **Drift** | The divergence between defined intent (what should be) and detected reality (what is). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.lan`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on text data for generation and reasoning tasks. |
| **Orchestrator** | The component or node that coordinates deployment and configuration across multiple machines. |
| **RAM** | Random Access Memory — the system's working memory, measured here in gigabytes. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access, used by Ansible to execute commands. |
| **Systemd** | The init system and service manager for Linux; manages unit files that define how services start and run. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three characters (e.g., GPU, SSH, IaC). |
| **Unit** | In systemd, a file that defines a resource (service, mount, timer) and how it should be managed. |
| **YAML** | Yet Another Markup Language — a human-readable data serialization format widely used in configuration files. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:08 AM EST.*
