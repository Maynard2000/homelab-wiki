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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable over SSH on its configured port for Ansible playbook execution.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined, detected, or planned for this node.

### Model Workloads

`ai-master` has an empty `loaded_models` list. It does not run any LLM or inference workloads. For comparison:

| Node | Model | Port |
|---|---|---|
| `agx-orin` | Qwen4-35B-A3B-UD-IQ4_XS | `8080` |
| `maynard-Z170N-Gaming-5` | qwen2.5-coder-7b | `8080` |
| `ai-master` | *(none)* | — |

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is managed via systemd:

- **Unit**: `raphael-web.service`
- **Port**: `8090`
- **State**: `enabled` (starts on boot), confirmed `running`

The unit file is managed through the homelab IaC repo (`~/homelab-iac`). Any changes to the service definition flow through Ansible playbooks executed from this node itself — `ai-master` is both the orchestrator and a managed endpoint.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, with `profile_infra.yaml` as the authoritative state manifest and `inventory.json` as the source of truth for live addresses and specs.

Key [IaC](/glossary#iac) files:

| File | Purpose |
|---|---|
| `profile_infra.yaml` | Node state manifest (defined/detected/future) |
| `inventory.json` | Live addresses, specs, credentials |
| `ARCHITECTURE.md` | High-level architecture documentation |

The `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) records when the last discovery pass refreshed detected state.

### Network Topology

`ai-master` sits at the management layer of the homelab. It communicates with:

- **Inference nodes** (`agx-orin`, `maynard-Z170N-Gaming-5`) — for orchestration and model deployment
- **Pi-hole** (`pihole`) — DNS management node, also registered in the fleet
- **Orin Nano** (`orin-nano`) — additional edge node in the fleet

All inter-node communication uses SSH on the ports defined per-node in `inventory.json`. The Raphael web UI is accessible on port `8090` for operator dashboard access.

### Drift Monitoring

The `state_semantics` in `profile_infra.yaml` define three layers:

- **Defined**: Operator-authored intent; authoritative
- **Detected**: Machine-observed reality; read-only, refreshed by discovery
- **Future**: Planned work; excluded from drift calculations

For `ai-master`, all three layers align — `defined: active`, `detected: active`, `future: active` — with `drift: none`. This means the node is operating exactly as intended with no configuration divergence.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **IaC** | **Infrastructure as Code** — managing servers and services through declarative config files instead of manual setup. |
| **SSH** | **Secure Shell** — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | **Fully Qualified Domain Name** — the complete domain name for a host (e.g., `ai-master.home.local`). |
| **LLM** | **Large Language Model** — an AI model trained on text to generate, summarize, or reason about language. |
| **GPU** | **Graphics Processing Unit** — a specialized chip optimized for parallel math, used for AI inference. |
| **RAM** | **Random Access Memory** — a computer's working memory; measured in gigabytes (GB). |
| **Drift** | When a machine's actual state diverges from what the operator intended it to be. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages which services start on boot. |
| **Ansible** | An automation tool that executes playbooks (task lists) across multiple machines over SSH. |
| **Control Plane** | The management layer that orchestrates and configures other machines, as opposed to doing raw computation. |
| **Orchestrator** | The role responsible for coordinating deployments and configuration across a fleet of nodes. |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web.service` on port `8090`. |
| **Pi-hole** | A network-level ad and tracker blocker that also acts as a DNS server. |
| **JSON** | **JavaScript Object Notation** — a lightweight data format used here for `inventory.json`. |
| **YAML** | **YAML Ain't Markup Language** — a human-readable config format used for `profile_infra.yaml`. |
| **x86_64** | The 64-bit architecture used by most Intel and AMD desktop/laptop CPUs. |
| **aarch64** | The 64-bit ARM architecture, used by the Jetson AG

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:10 AM EST.*
