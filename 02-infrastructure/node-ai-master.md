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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable via SSH on the configured port and is registered in the homelab inventory (`registered: true`).

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by discovery. No other services are defined, detected, or planned for this node.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not host any LLM or inference model. Model workloads are assigned to:

- **`agx-orin`** — `Qwen4-35B-A3B-UD-IQ4_XS` (tier-2 deep strategist)
- **`maynard-Z170N-Gaming-5`** — `qwen2.5-coder-7b` (tier-1 fast tactician)

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed by the node's init system (resolved from inventory). The unit is set to `enabled`, meaning it starts on boot. There are no timer units, socket-activated services, or additional systemd drop-ins defined in the canonical profile.

### Ports & Network

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (HTTP) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (admin) |

Port `8090` serves the Raphael dashboard. SSH access is used by the Ansible orchestrator role to push playbooks to downstream nodes. No outbound-only services are defined in the profile.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the source of truth for:

- **`inventory.json`** — live host addresses, credentials, and variable definitions
- **`profile_infra.yaml`** — declarative intent for all nodes (roles, services, drift tracking)
- **Playbooks** — configuration management pushed to `agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, and `pihole`

The IaC repo lives at `~/homelab-iac` on this node. The inventory snapshot timestamp (`2026-12-03T13:50:21Z`) reflects the last discovery refresh.

### Drift Detection

Drift is computed by comparing `defined` (operator-authored intent) against `detected` (machine-observed reality). For `ai-master`, all three dimensions match:

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 | none |

No remediation playbooks are needed. The `future` list is empty — no planned changes are tracked.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means the system matches its specification. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.lan`). |
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled files rather than manual configuration. |
| **LLM** | Large Language Model — a neural network trained on text, used here for inference workloads on GPU nodes. |
| **Orchestrator** | A node or tool that automates the provisioning, configuration, and management of other machines. |
| **RAM** | Random Access Memory — volatile working memory; capacity resolved from inventory. |
| **RAG** | Retrieval-Augmented Generation — a technique combining a vector database with an LLM to ground responses in external knowledge. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution; used by Ansible to manage fleet nodes. |
| **Systemd** | The init system and service manager on most modern Linux distributions; controls boot-time services and unit lifecycle. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from initial letters of a phrase (e.g., RAM, SSH). |
| **Unit** | A systemd unit file — a configuration block defining a service, timer, socket, or other managed resource. |
| **x86_64** | The 64-bit instruction set architecture used by most Intel/AMD desktop and server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:41 PM EST.*
