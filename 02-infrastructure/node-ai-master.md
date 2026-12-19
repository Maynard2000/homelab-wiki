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

All endpoint values resolve at runtime from the canonical inventory source at `~/homelab-iac/inventory.json`. The node is **registered** (`registered: true`), meaning discovery agents can reach it and report state.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard — the web UI through which the homelab owner interacts with the fleet. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No future services are planned for this node.

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined** (`active`): Operator-authored intent — authoritative.
- **Detected** (`active`): Machine-observed reality — refreshed by discovery.
- **Future** (`active`): Planned state — excluded from drift calculations.

Because defined and detected both read `active`, drift is **none**. This is the cleanest possible state: the node is doing exactly what the operator intends.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the node from which Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and contains:

- **`profile_infra.yaml`** — the declarative node profile (schema v1.0), defining roles, services, and expected state for every registered node.
- **`inventory.json`** — the live inventory source providing IP addresses, SSH ports, FQDNs, RAM, OS, and other runtime-resolved values.
- **`ARCHITECTURE.md`** — fleet-level architecture documentation.

The `profile_infra.yaml` file uses `${INVENTORY.ai-master.*}` variable interpolation throughout, meaning hardware specs and endpoint details are never hardcoded — they resolve dynamically from `inventory.json` at parse time. This keeps the profile portable and avoids stale data when IPs or specs change.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |
| `8090` | `raphael-web` | HTTP |

Port `8090` is the only application-level port. SSH access uses the standard port defined in inventory. No other services (no `llama-server`, no `qdrant`, no `raphael-rag`) are defined or detected on this node — those run on the inference nodes.

### Systemd Unit

The `raphael-web.service` systemd unit manages the web dashboard process. It is set to `enabled`, meaning it starts automatically on boot. The detected state confirms it is currently `running`. No additional systemd units are defined for `ai-master`.

### Fleet Position

`ai-master` sits at the top of the fleet hierarchy as the orchestrator. It does not participate in the tiered inference architecture:

| Node | Tier | Role |
|---|---|---|
| `ai-master` | control | orchestration, web UI |
| `maynard-Z170N-Gaming-5` | tier-1 | fast tactical inference |
| `agx-orin` | tier-2 | deep strategic inference |

The node's `loaded_models: []` confirms it runs zero models. All LLM serving is delegated downstream.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote machines via YAML-based playbooks. |
| **Control plane** | The management layer that orchestrates other nodes rather than running workloads itself. |
| **Drift** | The difference between defined (intended) state and detected (actual) state. `none` means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.lan`). |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files rather than manual setup. |
| **Inventory** | The canonical registry of all nodes, their endpoints, and hardware specs (`inventory.json`). |
| **LLM** | Large Language Model — the AI models served by the inference nodes, not by `ai-master`. |
| **Orchestrator** | The node or tool that coordinates configuration and deployment across the fleet. |
| **Playbook** | An Ansible YAML file defining a set of tasks to execute on target nodes. |
| **Profile** | The declarative description of a node's expected state in `profile_infra.yaml`. |
| **Raphael** | The homelab's operator-facing web dashboard and AI assistant system. |
| **SSH** | Secure Shell — the encrypted protocol used for remote terminal access to nodes. |
| **Systemd** | The init system and service manager on modern Linux; manages unit files like `raphael-web.service`. |
| **Unit** | A systemd-managed service, timer, or other resource defined by a `.service` file. |
| **Variable interpolation** | Substituting `${INVENTORY.*}` placeholders with live values from `inventory.json` at parse time. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:40 PM EST.*
