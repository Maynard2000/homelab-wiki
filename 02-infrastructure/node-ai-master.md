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

This is the operator-facing web dashboard for the Raphael system. No other services are defined, detected, or planned for this node.

### Model Workloads

`loaded_models: []` — this node hosts no LLM or inference models. It is purely an orchestration and UI host.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

### Service Management

The `raphael-web` service is managed via systemd (`raphael-web.service`) and listens on port `8090`. It is set to `enabled` state, ensuring it starts on boot. Detection confirms it is currently `running`.

### Drift Monitoring

Drift is computed by comparing `defined` vs. `detected` across status, roles, and services. For `ai-master`, drift is **none** — the node is fully aligned with its declared intent. This clean state makes `ai-master` a reliable anchor for fleet-wide drift detection: if other nodes show drift, it can be distinguished from orchestrator-side misconfiguration.

### Fleet Position

| Node | Role | Accelerator | Drift |
|---|---|---|---|
| `ai-master` | control-plane, orchestrator | none | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | present |

`ai-master` is the only node with zero drift and zero model load — it is the stable control anchor of the fleet.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **Control plane** | The management layer that orchestrates and monitors other nodes, as opposed to running workloads itself. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means the node matches its configuration exactly. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — a machine learning model trained on text data to generate and process language. |
| **Orchestrator** | The component or node responsible for coordinating and automating tasks across multiple systems. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAM** | Random Access Memory — the system's working memory, measured here in gigabytes. |
| **Raphael** | The homelab's AI assistant system; `raphael-web` is its operator-facing dashboard. |
| **SSH** | Secure Shell — the protocol used for encrypted remote terminal access to a machine. |
| **systemd** | The init system and service manager used on most modern Linux distributions; manages service lifecycle. |
| **UI** | User Interface — the visual dashboard or screen through which the operator interacts with the system. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:20 AM EST.*
