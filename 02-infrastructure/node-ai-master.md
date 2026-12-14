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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in intent and confirmed `running` in detection, with no drift.

### Loaded Models

None. The `loaded_models` list is empty. This node does not host any LLM or inference workloads.

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed via `raphael-web.service` under systemd (or the node's configured init system). It is set to `enabled`, meaning it starts automatically on boot. The service listens on port **8090**.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are executed against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest, with a schema version of `1.0` and an inventory snapshot timestamp of `2026-12-03T13:50:21Z`.

### State Semantics

The homelab uses a three-state model across all nodes:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

On `ai-master`, all three states align — `defined: active`, `detected: active`, `future: active` — yielding **drift: none**. This is the cleanest state in the fleet, in contrast to `agx-orin` which currently shows `drift: present` (defined as active but detected as unreachable).

### Fleet Context

`ai-master` sits alongside these nodes in the fleet:

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `orin-nano` | registered, specs TBD | TBD |
| `pihole` | DNS/ad-blocking | none |

The architecture follows a hub-and-spoke model: `ai-master` orchestrates, GPU nodes compute, and infrastructure nodes (like `pihole`) provide supporting services.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.lan`) |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference |
| **LLM** | Large Language Model — an AI model trained on text, used for generation and reasoning tasks |
| **RAM** | Random Access Memory — the system's working memory |
| **SSH** | Secure Shell — the protocol used for remote terminal access to machines |
| **UI** | User Interface — the visual dashboard or screen a human interacts with |
| **Drift** | A mismatch between what you declared (`defined`) and what the machine actually reports (`detected`) |
| **Ansible** | An automation tool that pushes configuration and commands to remote machines over SSH |
| **Systemd** | The default init system on most modern Linux distributions; manages services and boot processes |
| **Hub-and-spoke** | An architecture where one central node (hub) controls and coordinates multiple peripheral nodes (spokes) |
| **Orchestrator** | The node responsible for launching and managing playbooks or tasks across other machines |
| **Inventory** | A JSON file listing all known nodes, their addresses, and hardware specs |
| **Playbook** | An Ansible script that defines a sequence of tasks to execute on target nodes |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:16 PM EST.*
