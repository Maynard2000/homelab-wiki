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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. No future services are planned for this node.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This node does not run any LLM or inference workloads.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. All node profiles, service definitions, and drift calculations are driven from `profile_infra.yaml` within that repo.

The `state_semantics` in `profile_infra.yaml` govern how `ai-master` evaluates the fleet:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

### systemd Unit

The sole service unit is `raphael-web.service`, bound to port `8090`. It is enabled at boot and confirmed running. No other systemd units are declared for this node in the infrastructure profile.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web :8090 | raphael-web :8090 (running) | none |

Zero drift across all dimensions. The node is fully aligned with its declared intent.

### Fleet Position

`ai-master` sits at the top of the management hierarchy. It does not participate in inference routing or model serving. Its relationship to other nodes is purely operational:

| Node | Relationship |
|---|---|
| `agx-orin` | Managed via Ansible; inference offloaded |
| `maynard-Z170N-Gaming-5` | Managed via Ansible; inference offloaded |
| `orin-nano` | Managed via Ansible |
| `pihole` | Managed via Ansible |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. |
| **Control plane** | The management layer responsible for orchestrating, monitoring, and coordinating other nodes — as opposed to doing the actual compute work. |
| **Drift** | The difference between what is *defined* (intended state) and what is *detected* (actual observed state). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.homelab.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files rather than manual setup. |
| **LLM** | Large Language Model — an AI model trained on text data to generate, summarize, or reason about language. |
| **Orchestrator** | A system or node that coordinates and automates tasks across other machines. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. |
| **Raphael** | The custom web UI and RAG system built for this homelab, providing the operator dashboard and retrieval-augmented generation capabilities. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with a knowledge retrieval system (like a vector database) to ground responses in real data. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages how services start, stop, and restart. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:26 AM EST.*
