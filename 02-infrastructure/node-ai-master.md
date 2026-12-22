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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable via SSH on the configured port for Ansible playbook execution.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the Raphael web UI — the operator-facing dashboard for the homelab. It is the only service declared on this node, reinforcing its role as a lightweight management endpoint rather than a workload host.

### Status & Drift

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | `control-plane`, `ansible-orchestrator` | same | none |
| Services | `raphael-web` | `raphael-web` | none |
| Loaded models | `[]` | `[]` | none |

Zero drift across all dimensions. The node's declared intent in `profile_infra.yaml` is a perfect match for observed reality.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks target the other registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`) over SSH.

### Raphael Web UI

The `raphael-web.service` systemd unit binds to port **8090** and is set to `enabled`, meaning it starts on boot. This service serves the operator dashboard and is the primary interface for monitoring fleet state, drift, and node health.

### systemd

The node uses the init system declared in `${INVENTORY.ai-master.init}` (resolved from inventory). The single managed unit is:

- **`raphael-web.service`** — port 8090, state enabled

No other systemd units are declared in `profile_infra.yaml` for this node.

### Network Ports

| Port | Service | Direction |
|---|---|---|
| `${INVENTORY.ai-master.ssh_port}` | SSH (Ansible) | inbound |
| `8090` | `raphael-web` | inbound |

Only two ports are relevant: [SSH](/glossary#ssh) for [Ansible](/glossary#ansible) orchestration and 8090 for the web dashboard. No inference ports (8080, 6333, 8002) are declared here — those belong to the [GPU](/glossary#gpu) nodes.

### Inventory Snapshot

The current inventory snapshot timestamp is `2026-12-03T13:50:21Z`. All variable interpolations (`${INVENTORY.ai-master.*}`) resolve against this snapshot.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via SSH. Playbooks are written in YAML and pushed from a control node to targets. |
| **Control plane** | The management layer of a system — the node responsible for orchestrating, configuring, and monitoring other nodes rather than running workloads itself. |
| **Drift** | The difference between *defined* intent (what the operator declared should be true) and *detected* reality (what is actually observed on the machine). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.local`), including both hostname and domain. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference and training workloads. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files (YAML, JSON) rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment, configuration, and lifecycle of services across multiple machines. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. Written in YAML, executed from the orchestrator. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. Measured in gigabytes (GB) in this homelab. |
| **Raphael** | The custom web UI and RAG (Retrieval-Augmented Generation) system built for this homelab, providing the operator dashboard and AI-powered knowledge retrieval. |
| **RAG** | Retrieval-Augmented Generation — an AI architecture that combines a language model with a vector database to ground responses in specific, up-to-date documents. |
| **SSH** | Secure Shell — a cryptographic network protocol for securely accessing and executing commands on remote machines. The transport layer for all Ansible operations. |
| **systemd** | The default init system and service manager on most modern Linux distributions. Manages system startup, service lifecycle, and unit files. |
| **Unit** | In systemd, a unit is a single manageable entity (service, mount, timer, etc.). `raphael-web.service` is a service-type unit. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. Distinguishes `ai-master` from the ARM-based `agx-orin`. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:58 PM EST.*
