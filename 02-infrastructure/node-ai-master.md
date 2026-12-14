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

The node is registered in the inventory and reachable. All endpoint values resolve dynamically from `inventory.json` at profile-render time.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. No other services are defined, detected, or planned for this node.

### Model Workloads

`loaded_models: []` — this node hosts no LLM or inference models. It is purely an orchestration and UI host.

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed by the system init system (resolved from `${INVENTORY.ai-master.init}`). The unit is declared `enabled`, meaning it starts on boot. Detection confirms it is actively running on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

### State Semantics

The homelab uses a three-state model across all nodes:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

For `ai-master`, all three states align — `defined: active`, `detected: active`, `future: active` — yielding **drift: none**. This is the cleanest possible state: the node is doing exactly what it is declared to do.

### Network Exposure

The only exposed port is `8090` for `raphael-web`. No inference ports (e.g., `8080` for llama-server, `6333` for Qdrant) are present on this node — those are bound to the GPU-equipped workers.

### Relationship to Other Nodes

| Node | Role | Relationship |
|---|---|---|
| `agx-orin` | edge-ai-worker | Orchestrated by ai-master |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Orchestrated by ai-master |
| `orin-nano` | registered | Orchestrated by ai-master |
| `pihole` | registered | Orchestrated by ai-master |

`ai-master` does not participate in inference routing or model serving. It manages the fleet declaratively through `profile_infra.yaml` and `inventory.json`, and provides the Raphael web dashboard on port `8090` for operator interaction.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.lan`) |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`); `none` means perfect alignment |
| **Control Plane** | The management layer that orchestrates and configures other nodes, as opposed to running workloads itself |
| **Ansible Orchestrator** | The node from which Ansible playbooks are executed to configure the rest of the fleet |
| **Systemd** | The init system and service manager on modern Linux; `.service` units are managed by it |
| **LLM** | Large Language Model — AI models for text generation, served here via `llama-server` on GPU nodes |
| **GPU** | Graphics Processing Unit — hardware accelerator used for AI inference; absent on `ai-master` |
| **Raphael** | The homelab's operator-facing web UI and knowledge system, served on port `8090` from `ai-master` |
| **Inventory** | The `inventory.json` file that holds live addresses, specs, and connection details for all nodes |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute against target nodes |
| **Schema Version** | The version of the `profile_infra.yaml` format (`1.0`), ensuring consistent parsing |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:06 PM EST.*
