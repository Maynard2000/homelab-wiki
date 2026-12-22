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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable over SSH on the configured port for Ansible playbook execution.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard that presents homelab status, node health, and model information. It is managed as a systemd unit (`raphael-web.service`) and is the only service running on this node.

No inference services (`llama-server`, `raphael-rag`, `qdrant`) are defined or detected here. Those run on `agx-orin` and `maynard-Z170N-Gaming-5`.

### Status & Drift

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web | raphael-web | none |
| Loaded models | (empty) | (empty) | none |

Zero drift across all dimensions. The node's declared intent in `profile_infra.yaml` perfectly matches observed reality.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the **Ansible control node**. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node target all registered fleet nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`, and others).

The `profile_infra.yaml` file serves as the single source of truth for node intent. It uses a `defined / detected / future` state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

### Service Wiring

The `raphael-web` service binds to port **8090** and is managed via `raphael-web.service` (systemd). It is set to `enabled`, meaning it starts on boot. The service is detected as `running`, confirming it is operational.

### Inventory Integration

All hardware specs and endpoint details use `${INVENTORY.ai-master.*}` variable interpolation. This means:

- IP address, SSH port, and FQDN are not hardcoded in `profile_infra.yaml`
- RAM, OS, init system, and Docker status resolve from `inventory.json`
- The inventory snapshot date is `2026-12-03T13:50:21Z`

This design keeps `profile_infra.yaml` portable and avoids duplicating network details that may change.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|---|---|---|
| `agx-orin` | tier-2-deep-strategist, edge-ai-worker | Managed by ai-master; runs inference |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician, bare-metal-inference | Managed by ai-master; runs inference |
| `orin-nano` | registered | Managed by ai-master |
| `pihole` | registered | Managed by ai-master |

`ai-master` does not run any model inference. Its `loaded_models` list is empty. All GPU workloads are delegated to the accelerator-equipped nodes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. It requires no agent on target nodes. |
| **Control plane** | The management layer of a system responsible for orchestrating, configuring, and monitoring other nodes — as opposed to the data plane, which handles actual workloads. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means the system matches its specification exactly. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.local`), including both hostname and domain. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference and training workloads. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or role that coordinates and automates the deployment, configuration, and lifecycle of services across multiple nodes. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. Measured in gigabytes (GB) on these nodes. |
| **Raphael** | The custom web UI and RAG (Retrieval-Augmented Generation) system built for this homelab. The web component runs on `ai-master` at port 8090. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with a vector database to ground responses in specific knowledge. |
| **SSH** | Secure Shell — a cryptographic network protocol for securely accessing and managing remote machines. Used by Ansible to execute playbooks. |
| **systemd** | The default init system and service manager on most modern Linux distributions. Manages system services via unit files (e.g., `raphael-web.service`). |
| **Unit** | In systemd, a unit is a service definition file that describes how to start, stop, and manage a process. Units end in `.service`, `.timer`, `.mount`, etc. |
| **x86_64** |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:53 AM EST.*
