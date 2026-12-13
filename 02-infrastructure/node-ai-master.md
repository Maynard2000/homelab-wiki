# Compute Node: ai-master

## Purpose & Architecture

`ai-master` is the **control plane and Ansible orchestrator** for the homelab. It is a standard x86_64 machine with no GPU accelerator, serving as the central management node that drives configuration, deployment, and service lifecycle across the rest of the fleet. Its sole defined service is `raphael-web`, the web interface layer, running on port 8090.

Unlike the AI inference nodes (`agx-orin`, `maynard-Z170N-Gaming-5`), `ai-master` carries no model workloads. Its `loaded_models` list is empty. This is intentional: the node's role is orchestration, not computation. It issues playbooks, manages inventory state, and hosts the Raphael web UI that provides the operator-facing dashboard.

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

Hardware model, RAM, OS, init system, and Docker availability are resolved dynamically from `inventory.json` via variable interpolation in `profile_infra.yaml`. The node has no dedicated GPU — all inference work is offloaded to `agx-orin` (Jetson AGX Orin) and `maynard-Z170N-Gaming-5` (GTX 1080 Ti).

### Service: raphael-web

The single service on this node:

| Property | Value |
|---|---|
| Name | `raphael-web` |
| Port | `8090` |
| Unit | `raphael-web.service` |
| State | enabled (defined & detected) |

This is the web frontend for the Raphael system. It is defined as `enabled` in the profile and confirmed `running` by discovery. No future services are planned for this node.

### State Semantics

The profile uses a three-state model:

- **defined** — operator-authored intent; authoritative source of truth
- **detected** — machine-observed reality; refreshed by discovery runs
- **future** — planned work; excluded from drift calculations

For `ai-master`, `defined` and `detected` are in full alignment. No drift exists.

## Deployment & Wiring

### Endpoint

| Property | Value |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All connection details resolve from `inventory.json`. The node is registered (`registered: true`) and reachable via SSH on its configured port.

### Systemd

The `raphael-web.service` unit is enabled at boot. As the control-plane node, it does not run inference daemons (`llama-server`, `qdrant`, `raphael-rag`) — those are deployed to `agx-orin` and `maynard-Z170N-Gaming-5` via Ansible playbooks originating from this node.

### Ansible Orchestration

`ai-master` hosts the `homelab-iac` repository at `~/homelab-iac`. The `profile_infra.yaml` file references this repo as the `iac_repo` and pulls the inventory snapshot from `~/homelab-iac/inventory.json`. Playbooks executed from this node configure remote services on other nodes — for example, enabling `llama-server.service` on `agx-orin` or deploying `raphael-rag.service`.

### Port Map (Fleet Context)

For reference, here is how `ai-master` fits into the broader service topology:

| Node | Service | Port |
|---|---|---|
| `ai-master` | raphael-web | `8090` |
| `agx-orin` | qdrant | `6333` |
| `agx-orin` | raphael-rag | `8002` |
| `agx-orin` | llama-server | `8080` |
| `maynard-Z170N-Gaming-5` | llama-server | `8080` |

`ai-master` does not expose inference or vector-DB ports. It only serves the web UI on 8090.

### Drift Monitoring

The status block tracks drift across defined, detected, and future states. Current reading:

```
status:
  defined: active
  detected: active
  future: active
  drift: none
  loaded_models: []
```

No remediation is required. The node is healthy and fully aligned with its declared profile.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Control Plane** | The node responsible for managing and coordinating other nodes rather than doing direct work itself. Think of it as the "manager" in a manager/worker setup. |
| **Ansible** | An open-source automation tool that configures and deploys software across multiple machines using YAML-based playbooks. No agent needed on target machines — it uses SSH. |
| **Drift** | The difference between what you *declared* should be running (defined) and what is *actually* running (detected). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a machine (e.g., `ai-master.home.lan`), as opposed to just a hostname or bare IP. |
| **GPU** | Graphics Processing Unit — a specialized chip optimized for parallel math, commonly used for AI inference. `ai-master` has none; other nodes do. |
| **IaC** | Infrastructure as Code — the practice of managing servers and services through version-controlled config files rather than manual setup. |
| **Playbook** | An Ansible file describing a sequence of tasks to automate on remote machines. |
| **RAM** | Random Access Memory — the working memory of a computer. Measured in gigabytes (GB). |
| **RAG** | Retrieval-Augmented Generation — an AI technique where a language model fetches relevant documents from a vector database before answering, improving accuracy. |
| **SSH** | Secure Shell — the protocol used to remotely log into and control a machine over a network. |
| **Systemd** | The init system and service manager on most modern Linux distributions. It starts, stops, and monitors services like `raphael-web.service`. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/laptop CPUs, as opposed to ARM (used by the Jetson nodes). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:31 PM EST.*
