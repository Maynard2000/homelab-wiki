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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, consistent with the node's orchestration-only mandate. No inference engines, vector databases, or RAG services run here; those are co-located on `agx-orin` (ports `6333`, `8002`, `8080`) and `maynard-Z170N-Gaming-5` (port `8080`).

### Loaded Models

```
loaded_models: []
```

Empty. This node does not load or serve any language models.

## Deployment & Wiring

### Systemd

The `raphael-web.service` unit is defined as `enabled`, meaning it starts on boot. The detected state confirms it is currently `running` on port `8090`. No drift exists between the defined and detected service states.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

### Fleet Position

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |

`ai-master` sits above the inference tier. It does not participate in model serving but manages the nodes that do.

### Drift Status

All dimensions report **no drift**:

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web :8090 | raphael-web :8090 running | none |

This clean state means the node's declared configuration in `profile_infra.yaml` is fully in sync with observed reality. No remediation playbooks are needed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`) |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM pulls in external documents before answering |
| **GPU** | Graphics Processing Unit — a specialized chip for parallel compute, commonly used for AI inference |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **systemd** | The init system and service manager on most modern Linux distributions; controls what runs at boot |
| **drift** | A mismatch between declared intent (`defined`) and observed reality (`detected`) |
| **Ansible** | An automation tool that pushes configuration and commands to remote nodes over SSH |
| **playbook** | An Ansible file describing a sequence of tasks to execute on target nodes |
| **inventory** | A JSON/YAML file listing all managed nodes, their addresses, and hardware specs |
| **control plane** | The management layer that orchestrates other nodes rather than doing direct work |
| **orchestrator** | A system or node that coordinates and automates actions across a fleet |
| **x86_64** | The 64-bit instruction set architecture used by most Intel/AMD desktop and server CPUs |
| **aarch64** | The 64-bit ARM instruction set architecture, used by Raspberry Pi, Jetson, and Apple Silicon |
| **nvgpu** | NVIDIA GPU — specifically the integrated GPU on NVIDIA SoC modules like the Jetson AGX Orin |
| **LLM** | Large Language Model — an AI model trained on text to generate and understand language |
| **vector database** | A database optimized for storing and searching high-dimensional embeddings (e.g., Qdrant) |
| **unit** | A systemd unit file — the configuration that tells systemd how to start/stop a service |

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:10 AM EST.*
