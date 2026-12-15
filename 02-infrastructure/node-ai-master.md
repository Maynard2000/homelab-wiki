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

The node is **registered** (`registered: true`) and reachable. All endpoint values resolve from `inventory.json` at profile-render time.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined, detected, or planned for this node.

### Model Workloads

`loaded_models: []` — this node hosts no LLM or inference models. It is purely an orchestration and UI host.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with `inventory.json` as the single source of truth for node addresses, credentials, and hardware specs. The `profile_infra.yaml` file consumes that inventory via `${INVENTORY.<node>.<key>}` interpolation to produce a declarative profile of every node's intent, detected state, and future plans.

### Drift Detection

The state semantics follow a three-layer model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

For `ai-master`, all three layers agree: `defined: active`, `detected: active`, `future: active`, with `drift: none`. This means the node is operating exactly as intended with no configuration drift.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the only application port. SSH access uses the port defined in inventory. No firewall rules, reverse proxies, or additional service ports are declared for this node in the canonical files.

### Systemd Units

The single systemd unit is `raphael-web.service`, declared `enabled` (starts on boot) and confirmed `running`. No other units are defined or detected.

### Playbook & Repo Layout

The IaC repo at `~/homelab-iac` contains:

- `inventory.json` — live addresses and specs for all nodes
- `profile_infra.yaml` — declarative node profiles with defined/detected/future state
- `ARCHITECTURE.md` — high-level architecture documentation

Playbooks are issued from `ai-master` against the fleet. The inventory snapshot date is `2026-12-03T13:50:21Z`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.lan`) |
| **SSH** | Secure Shell — encrypted remote terminal protocol for administering machines |
| **LLM** | Large Language Model — AI models that generate text, hosted on inference nodes |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, used for AI inference |
| **Drift** | Mismatch between declared intent (`defined`) and observed reality (`detected`) |
| **systemd** | Linux init system and service manager; `.service` units define managed processes |
| **Ansible** | Automation tool for configuring and provisioning multiple machines from a central orchestrator |
| **Control plane** | The management layer that directs other nodes, as opposed to doing raw computation |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web` on port `8090` |
| **inventory.json** | The single source of truth for all node addresses, hardware specs, and connection details |
| **profile_infra.yaml** | Declarative YAML file describing each node's roles, services, and state across defined/detected/future layers |

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:26 AM EST.*
