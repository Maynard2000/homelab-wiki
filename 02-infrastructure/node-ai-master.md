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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, consistent with the node's orchestration-only role. No inference servers (`llama-server`), vector databases (`qdrant`), or RAG endpoints (`raphael-rag`) are hosted here; those run on the inference nodes.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not load or serve any LLM weights.

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts automatically on boot. The detected state confirms it is currently `running` on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

| Tier | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is **none** — both tiers agree on status (`active`), roles (`control-plane`, `ansible-orchestrator`), and services (`raphael-web` on `8090`).

### Fleet Position

`ai-master` is one of several registered nodes. It is the only node with the `control-plane` and `ansible-orchestrator` roles. Other nodes (`maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`) are managed *by* this node but run their own workload-specific services.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers via declarative config files instead of manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `ai-master.home.lan`) |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents before answering, improving accuracy |
| **LLM** | Large Language Model — the AI models (like Qwen) that generate text responses |
| **Drift** | Mismatch between what you *intended* (`defined`) and what the machine is *actually doing* (`detected`) |
| **Orchestrator** | The node that sends commands and playbooks to other nodes, rather than running workloads itself |
| **Control Plane** | The management layer of a system — handles configuration, deployment, and monitoring rather than raw compute |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages how services start, stop, and restart |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage multiple machines from a single control node |
| **GPU** | Graphics Processing Unit — a specialized chip for parallel computation, commonly used for AI inference |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs |
| **Playbook** | An Ansible YAML file containing a sequence of tasks to automate on target nodes |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:32 PM EST.*
