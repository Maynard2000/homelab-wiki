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

All endpoint values resolve at runtime from `inventory.json`. The node is **registered** (`registered: true`) and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard — a web UI that surfaces homelab status, node health, and model availability. It is defined as `enabled` in the profile and confirmed `running` in detection, with no drift.

No other services are defined, detected, or planned for this node. Its `future` arrays for both roles and services are empty.

### Model Workloads

`loaded_models: []` — `ai-master` hosts no LLM or inference models. This is by design. The inference nodes handle all model serving:

| Node | Model | Port |
|---|---|---|
| `agx-orin` | Qwen4-35B-A3B-UD-IQ4_XS | `8080` |
| `maynard-Z170N-Gaming-5` | qwen2.5-coder-7b | `8080` |

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed by the system's init system (resolved from `${INVENTORY.ai-master.init}`). The unit is set to `enabled`, meaning it starts on boot. Detection confirms it is actively running on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state document — it defines what each node *should* look like, and discovery refreshes what each node *actually* looks like. Drift is computed by comparing `defined` vs. `detected` states.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |
| `8090` | raphael-web | HTTP |

Only two ports are relevant on this node: SSH for management access and `8090` for the Raphael dashboard. No inference ports (`8080`, `6333`, `8002`) are present — those belong to the GPU nodes.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | 2 | 2 | none |
| Services | 1 | 1 | none |

`ai-master` is fully converged. No remediation playbooks are needed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **IaC** | *Infrastructure as Code* — managing servers through declarative config files (like YAML) instead of manual setup. |
| **SSH** | *Secure Shell* — encrypted remote login protocol used to manage machines over the network. |
| **LLM** | *Large Language Model* — an AI model trained on text that can generate, summarize, and reason about language. |
| **GPU** | *Graphics Processing Unit* — a specialized chip optimized for parallel math, repurposed for AI inference. |
| **Drift** | The gap between what you *declared* a system should be (`defined`) and what it *actually* is (`detected`). Zero drift = fully converged. |
| **Systemd** | The init system and service manager on most modern Linux distros; handles starting, stopping, and enabling services at boot. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and deploy software across multiple machines from a single control node. |
| **Control plane** | The node responsible for managing and coordinating other nodes — it issues commands but doesn't do heavy lifting itself. |
| **FQDN** | *Fully Qualified Domain Name* — the complete domain name of a machine (e.g., `ai-master.home.lan`), as opposed to a bare hostname or raw IP. |
| **Raphael** | The custom web dashboard for this homelab, serving on port `8090` from `ai-master`. Provides operator-facing visibility into fleet status. |
| **Playbook** | An Ansible YAML file describing a sequence of tasks to execute on target nodes — the unit of automation. |
| **Inventory** | The `inventory.json` file that maps logical node names to live addresses, credentials, and hardware specs. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:04 AM EST.*
