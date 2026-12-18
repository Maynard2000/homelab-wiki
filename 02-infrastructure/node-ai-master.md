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

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service running on this node. No inference engines, vector databases, or RAG services are hosted here; those live on `agx-orin` and `maynard-Z170N-Gaming-5`.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not run any LLM or inference workloads.

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is `raphael-web.service`, bound to port **8090**. It is enabled at boot and confirmed running in the detected state. No other systemd units are declared for this node in `profile_infra.yaml`.

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |

Port 8090 is the only declared listener. SSH access uses the port defined in `${INVENTORY.ai-master.ssh_port}`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with `inventory.json` as the single source of truth for node addresses, credentials, and hardware specs. The `profile_infra.yaml` file references these values via `${INVENTORY.<node>.<key>}` interpolation, keeping secrets and dynamic values out of the declarative profile.

### Drift Monitoring

The `state_semantics` block in `profile_infra.yaml` defines three states:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

For `ai-master`, all three states align: `defined: active`, `detected: active`, `future: active`, with `drift: none`. Both roles (`control-plane`, `ansible-orchestrator`) are defined and detected with no discrepancy. The `future` list is empty — no planned additions.

### Playbook Integration

As the orchestrator node, `ai-master` does not run fleet-wide playbooks itself in a separate context — it *is* the Ansible control node. Playbooks targeting other nodes (e.g., deploying `llama-server` to `maynard-Z170N-Gaming-5` or `qdrant` to `agx-orin`) are executed from this machine. The inventory snapshot timestamp (`2026-12-03T13:50:21Z`) reflects the last discovery refresh.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | **Infrastructure as Code** — managing servers and services through declarative config files rather than manual setup. |
| **SSH** | **Secure Shell** — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | **Fully Qualified Domain Name** — the complete domain name (e.g., `ai-master.home.lan`) that uniquely identifies a host on the network. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages which programs start at boot and stay running. |
| **Drift** | A mismatch between what you *declared* should be running (defined) and what is *actually* running (detected). Zero drift means intent matches reality. |
| **Control plane** | The management layer that configures and monitors other nodes, as opposed to doing the actual work (like inference). |
| **Ansible** | An automation tool that pushes configuration and commands to remote machines over SSH using YAML playbooks. |
| **RAG** | **Retrieval-Augmented Generation** — a technique where an LLM pulls in relevant documents before answering, improving accuracy. |
| **LLM** | **Large Language Model** — an AI model trained on text that can generate responses, write code, etc. |
| **GPU** | **Graphics Processing Unit** — a specialized chip optimized for parallel math, used for fast AI inference. |
| **Playbook** | A YAML file in Ansible that describes a set of tasks to run on target machines. |
| **Inventory** | The `inventory.json` file listing all nodes, their addresses, and hardware specs — the single source of truth for the fleet. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:17 PM EST.*
