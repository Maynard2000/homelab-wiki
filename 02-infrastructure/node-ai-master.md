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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in the desired state and confirmed `running` in detected state, contributing to the zero-drift status.

No other services (no `llama-server`, no `qdrant`, no `raphael-rag`) are defined or detected on this node. Those services live on the inference nodes:

- **`agx-orin`** hosts `qdrant` (port `6333`), `raphael-rag` (port `8002`), and `llama-server` (port `8080`).
- **`maynard-Z170N-Gaming-5`** hosts `llama-server` (port `8080`) running `qwen2.5-coder-7b`.

### Model Workloads

`loaded_models: []` — this node loads zero models. It is purely an orchestration and UI host.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest, using a three-state model:

- **`defined`** — operator-authored intent (authoritative)
- **`detected`** — machine-observed reality (read-only, refreshed by discovery)
- **`future`** — planned work (excluded from drift calculations)

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is **none** across all dimensions.

### systemd Units

The single service unit `raphael-web.service` is managed by the node's init system (resolved dynamically from inventory). It is configured as `enabled`, meaning it starts on boot. Port `8090` is the sole externally-facing port on this node.

### Network Exposure

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (operator UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (management) |

No inference ports (`8080`, `6333`, `8002`) are open on this node.

### Playbook & Inventory Integration

The node's state is captured in `profile_infra.yaml` under the `ai-master` key. The inventory snapshot timestamp is `2026-12-03T13:50:21Z`. All hardware specs use `${INVENTORY.ai-master.*}` variable interpolation, meaning live values are pulled from `inventory.json` at playbook execution time rather than hardcoded.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|---|---|---|
| `agx-orin` | edge-ai-worker | Managed by ai-master; currently unreachable (drift: present) |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Managed by ai-master; active, running `qwen2.5-coder-7b` |
| `orin-nano` | registered | Managed by ai-master |
| `pihole` | registered | Managed by ai-master |

`ai-master` does not participate in inference routing. It delegates all model serving to GPU nodes and focuses on fleet management, configuration drift detection, and the Raphael dashboard.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **SSH** | Secure Shell — encrypted remote terminal protocol used to manage nodes |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `ai-master.home.lan`) |
| **systemd** | The init system and service manager on most modern Linux distributions; handles starting/stopping services |
| **UI** | User Interface — the visual dashboard presented to the operator |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, used here for AI inference |
| **RAM** | Random Access Memory — the node's working memory |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage multiple machines from a central orchestrator |
| **Drift** | The difference between defined (desired) state and detected (actual) state; zero drift means everything matches |
| **Playbook** | An Ansible script (YAML) that describes the desired configuration to apply to target nodes |
| **Inventory** | A JSON file listing all nodes, their addresses, and hardware specs — the source of truth for variable interpolation |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web.service` on port `8090` |
| **LLM** | Large Language Model — an AI model for text generation, served on inference nodes (not on `ai-master`) |
| **x86_64** | The 64-bit processor architecture used by most desktop/server CPUs (Intel, AMD) |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:08 PM EST.*
