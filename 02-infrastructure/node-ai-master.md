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

All endpoint values resolve at runtime from `inventory.json`. The node is **registered** (`registered: true`), meaning discovery and orchestration are active.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in intent and confirmed `running` in detection, with no drift.

No other services are defined, detected, or planned. The node's service footprint is intentionally minimal: it orchestrates, it does not serve inference or data workloads.

### Loaded Models

```
loaded_models: []
```

Empty. No LLM or vision models are loaded on this node. This is by design — `ai-master` is the brain that coordinates, not the muscle that computes.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the **Ansible orchestrator** for the entire fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across all registered nodes.

The `profile_infra.yaml` file serves as the single source of truth for node intent. It uses a three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

Drift is calculated by comparing `defined` against `detected`. For `ai-master`, drift is **none** across all dimensions.

### systemd Units

The node manages one systemd unit:

- **`raphael-web.service`** — serves the Raphael dashboard on port `8090`. State is `enabled`, meaning it starts on boot. Detection confirms it is currently `running`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the only application-level port. SSH access uses the port defined in inventory.

### Fleet Position

`ai-master` sits at the top of the orchestration hierarchy. It does not participate in inference routing or model serving. The GPU nodes (`agx-orin` with Orin nvgpu, `maynard-Z170N-Gaming-5` with GTX 1080 Ti) handle all compute-heavy workloads. `ai-master` ensures they are configured correctly and monitors their state through the `profile_infra.yaml` drift-detection pipeline.

### Registration & Discovery

The node is registered and actively discovered. Its `detected` roles match its `defined` roles exactly (`control-plane`, `ansible-orchestrator`), and its `detected` services match its `defined` services (`raphael-web` on `8090`, running). This clean state means no remediation playbooks are needed for this node at this time.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | **Infrastructure as Code** — managing servers and services through declarative config files rather than manual setup. |
| **SSH** | **Secure Shell** — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | **Fully Qualified Domain Name** — the complete domain name (e.g., `ai-master.homelab.local`) that uniquely identifies a host on the network. |
| **systemd** | The init system and service manager on most modern Linux distributions. It starts, stops, and monitors background services (called "units"). |
| **drift** | The gap between what you *intended* a system to look like (`defined`) and what it *actually* looks like (`detected`). Zero drift means intent and reality match. |
| **orchestrator** | A node or tool that coordinates and automates configuration across multiple machines — in this case, Ansible running from `ai-master`. |
| **control plane** | The management layer of a system — the part that makes decisions and issues commands, as opposed to the data plane that does the heavy lifting. |
| **inference** | Running a trained AI model to produce outputs (text, images, etc.) — as opposed to *training*, which is building the model. |
| **GPU** | **Graphics Processing Unit** — a specialized processor optimized for parallel math, used for AI inference and training. |
| **RAM** | **Random Access Memory** — the working memory of a computer. More RAM means more data can be processed simultaneously. |
| **nvgpu** | NVIDIA GPU — specifically the GPU hardware integrated into NVIDIA's Jetson and discrete GPU product lines. |
| **playbook** | An Ansible file containing a list of tasks to automate on remote machines — the unit of orchestration work. |
| **inventory** | A JSON or YAML file listing all managed nodes, their addresses, and their hardware specs — the roster Ansible operates against. |
| **LLM** | **Large Language Model** — an AI model trained on text data to generate, summarize, or reason about language (e.g., Qwen, Llama). |
| **Raphael** | The custom web UI and RAG system built for this homelab, serving as the operator's dashboard and AI interface. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:24 PM EST.*
