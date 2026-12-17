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
| Registered | `true` |

All endpoint values resolve at runtime from `inventory.json`. The node is registered and reachable.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service running on this node, consistent with its orchestration-only role. No inference servers (`llama-server`), vector databases (`qdrant`), or RAG endpoints (`raphael-rag`) are hosted here; those live on the GPU nodes.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not serve any LLM or vision model. Inference is delegated to:

- **`agx-orin`** — `Qwen4-35B-A3B-UD-IQ4_XS` (currently unreachable, drift present)
- **`maynard-Z170N-Gaming-5`** — `qwen2.5-coder-7b` (active, running on port `8080`)

## Deployment & Wiring

### Systemd Unit

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts on boot. The detected state confirms it is actively running on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with the inventory source at `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest, using a three-state model:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent (authoritative) |
| `detected` | Machine-observed reality (read-only) |
| `future` | Planned work (excluded from drift) |

Drift is calculated by comparing `defined` against `detected`. For `ai-master`, drift is **none** — the node is exactly as intended.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the sole application-facing port. SSH access uses the port defined in inventory.

### Fleet Position

`ai-master` sits at the top of the management hierarchy. It does not participate in the inference tier structure (`tier-1-fast-tactician`, `tier-2-deep-strategist`) that governs the GPU nodes. Its architecture reference is documented in `ARCHITECTURE.md` (`DIR-008`), with live addresses and specs resolving dynamically from `inventory.json` and `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. |
| **Control Plane** | The management layer responsible for orchestrating, deploying, and monitoring other nodes — as opposed to running workloads itself. |
| **Drift** | The difference between *defined* intent (what the operator wants) and *detected* reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. `ai-master` has none. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on text data to generate, summarize, or reason about language. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and lifecycle of services across other machines. |
| **RAG** | Retrieval-Augmented Generation — a technique that combines LLM output with retrieved documents from a vector database for more accurate answers. |
| **Raphael Web UI** | The operator-facing dashboard hosted on `ai-master` at port `8090`, providing a visual interface to the homelab. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages services via unit files. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs, as opposed to ARM-based architectures like aarch64. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:53 AM EST.*
