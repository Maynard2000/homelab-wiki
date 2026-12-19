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

All address and spec values resolve at runtime from `inventory.json`. The node is registered and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the operator-facing Raphael dashboard — the web UI through which the homelab owner interacts with the fleet. No other services are defined, detected, or planned.

### Loaded Models

None. The `loaded_models` array is empty. This is by design: `ai-master` is an orchestration node, not an inference node.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node for the entire homelab. The IaC repository lives at `~/homelab-iac`, and the canonical inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node push configuration to all registered fleet members.

The `profile_infra.yaml` file (schema version `1.0`) serves as the single source of truth for node intent. It uses a three-state model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is **none** — the node is fully converged.

### systemd Units

The sole service unit is `raphael-web.service`, bound to port `8090`. It is enabled at boot and confirmed running. No other systemd units are managed on this node.

### Fleet Position

`ai-master` sits at the top of the management hierarchy. It does not participate in the inference tier structure (`tier-1-fast-tactician`, `tier-2-deep-strategist`) that governs `maynard-Z170N-Gaming-5` and `agx-orin` respectively. Its role is purely administrative — issuing commands, not serving tokens.

### Inventory Snapshot

The current inventory snapshot timestamp is `2026-12-03T13:50:21Z`. All variable interpolations (`${INVENTORY.ai-master.*}`) resolve against this snapshot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.lan`) |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference |
| **RAM** | Random Access Memory — the working memory of a machine |
| **SSH** | Secure Shell — the encrypted protocol used for remote terminal access to servers |
| **systemd** | The init system and service manager on modern Linux; handles starting, stopping, and enabling services at boot |
| **Ansible** | An agentless automation tool that uses SSH and YAML playbooks to configure remote machines |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`) — drift means something changed unexpectedly |
| **Orchestrator** | A node or tool that coordinates and directs other machines, rather than doing the heavy lifting itself |
| **Control plane** | The management layer of a system — the part that decides what should happen, as opposed to the data plane that does the work |
| **Playbook** | An Ansible YAML file containing a list of tasks to execute on target nodes |
| **Inventory** | The JSON file listing all known hosts, their addresses, and their specs |
| **Raphael** | The custom web UI/dashboard for this homelab, served by `raphael-web.service` on port `8090` |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs |
| **Schema version** | A version tag on a config file that ensures parsers and tools agree on the file's structure |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:54 AM EST.*
