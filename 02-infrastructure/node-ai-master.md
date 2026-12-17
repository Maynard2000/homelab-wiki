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

```
loaded_models: []
```

Empty by design. `ai-master` does not host any LLM or inference model. Model workloads are assigned to:

- **`agx-orin`** — `Qwen4-35B-A3B-UD-IQ4_XS` (port 8080)
- **`maynard-Z170N-Gaming-5`** — `qwen2.5-coder-7b` (port 8080)

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed under systemd (init system resolved from inventory). The unit is set to `enabled`, meaning it starts on boot. The service listens on port **8090**.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest — it defines intent (`defined`), records observed reality (`detected`), and tracks planned work (`future`). Drift is computed by comparing `defined` against `detected`; `future` entries are excluded from drift calculations.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |
| `8090` | raphael-web | HTTP |

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 (running) | none |

Zero drift across all dimensions. The node is fully converged.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **IaC** | *Infrastructure as Code* — managing servers and services through declarative config files (like YAML) instead of manual setup. |
| **SSH** | *Secure Shell* — encrypted remote login protocol used to access and manage machines over the network. |
| **LLM** | *Large Language Model* — an AI model trained on massive text data to generate, summarize, or reason about language. |
| **GPU** | *Graphics Processing Unit* — a specialized chip optimized for parallel math, used for AI inference and training. |
| **RAM** | *Random Access Memory* — a computer's working memory; more RAM means more data can be processed simultaneously. |
| **Systemd** | The default init system on most modern Linux distributions; it starts, stops, and monitors services. |
| **Drift** | The gap between what you *intended* a system to look like (`defined`) and what it *actually* looks like (`detected`). Zero drift = fully converged. |
| **Control plane** | The management layer that configures and monitors other machines, as opposed to doing the actual work (like inference). |
| **Ansible** | An automation tool that uses YAML playbooks to configure and deploy software across multiple machines from a single orchestrator. |
| **FQDN** | *Fully Qualified Domain Name* — a machine's complete domain name (e.g., `ai-master.home.lan`), as opposed to a bare hostname or raw IP. |
| **Playbook** | An Ansible file describing a set of tasks to automate — e.g., "install this package, enable this service, copy this config." |
| **Inventory** | A structured list (typically JSON or YAML) of all machines in the fleet, their addresses, and their hardware specs. |
| **Raphael** | The custom web UI and RAG system built for this homelab, providing the operator dashboard and retrieval-augmented generation capabilities. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:59 AM EST.*
