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
| Registered | `true` |

The node is fully registered in the inventory and reachable. All endpoint values resolve at runtime from `inventory.json`, keeping the IaC definition portable across environments.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No future services are planned for this node.

### Loaded Models

```
loaded_models: []
```

The list is intentionally empty. `ai-master` does not host any LLM or inference model. Model workloads are distributed to:

- **`agx-orin`** — `Qwen4-35B-A3B-UD-IQ4_XS` (port 8080)
- **`maynard-Z170N-Gaming-5`** — `qwen2.5-coder-7b` (port 8080)

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state definition, with the latest inventory snapshot timestamped `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

| Tier | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

### Systemd Unit

The sole service on this node is managed via systemd:

- **Unit**: `raphael-web.service`
- **Port**: `8090`
- **State**: `enabled` (starts on boot)

### Drift & Health

Drift is **none** across all dimensions:

- **Status**: defined `active`, detected `active`
- **Roles**: both `control-plane` and `ansible-orchestrator` are defined and detected
- **Services**: `raphael-web` is defined as enabled and detected as running on port `8090`

No remediation is needed. The node is in a clean, converged state.

### Network Exposure

The only exposed port is **8090** for the Raphael web UI. SSH access is available on the configured `${INVENTORY.ai-master.ssh_port}`. No other inbound ports are defined or detected.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **LLM** | Large Language Model — AI models trained on massive text corpora for generation tasks |
| **RAM** | Random Access Memory — volatile working memory; capacity affects how many models/services fit |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **FQDN** | Fully Qualified Domain Name — the complete domain address (e.g., `ai-master.home.lan`) |
| **Drift** | Mismatch between defined intent and detected reality; indicates config divergence |
| **Systemd** | The init system and service manager on most modern Linux distributions |
| **Ansible** | Automation tool for configuring and managing fleets of machines via playbooks |
| **Playbook** | An Ansible script defining a sequence of configuration tasks to execute |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, used for AI inference |
| **Orchestrator** | The node that coordinates and dispatches configuration work to other nodes |
| **Control Plane** | The management layer that oversees fleet state without running primary workloads |
| **RAG** | Retrieval-Augmented Generation — technique combining LLMs with external knowledge retrieval |
| **Schema** | A structured format definition ensuring config files follow consistent rules |

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:42 AM EST.*
