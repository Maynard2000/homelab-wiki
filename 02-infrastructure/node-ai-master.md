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

The endpoint block follows the standard homelab convention: all live addresses and specs resolve dynamically from `inventory.json` at render time. No hard-coded IPs exist in `profile_infra.yaml`.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the Raphael web UI — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are declared or detected on this node.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not run any LLM or inference workloads. Model serving is handled exclusively by:

- **`agx-orin`** — `llama-server` on port `8080` (Qwen4-35B-A3B-UD-IQ4_XS)
- **`maynard-Z170N-Gaming-5`** — `llama-server` on port `8080` (qwen2.5-coder-7b)

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across all registered fleet nodes. The `profile_infra.yaml` file serves as the single source of truth for node intent (defined state), service declarations, and drift detection logic.

### Systemd Units

The node manages one systemd unit:

- **`raphael-web.service`** — binds to port `8090`, state `enabled` (starts on boot), confirmed `running` at discovery time.

No other systemd units are declared in the infrastructure profile for this node.

### Drift Detection

The state semantics follow the homelab's three-state model:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

For `ai-master`, `defined` and `detected` are in full alignment across status, roles, and services. Drift is **none**. The `future` array is empty — no planned additions.

### Fleet Position

`ai-master` is `registered: true` in the inventory. It sits at the top of the management hierarchy — it does not depend on other nodes for its own operation, but other nodes depend on it for configuration and deployment. The snapshot timestamp in `profile_infra.yaml` is `2026-12-03T13:50:21Z`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to machines |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.lan`) |
| **Drift** | Divergence between declared intent (`defined`) and observed reality (`detected`); signals misconfiguration or manual changes |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart |
| **Unit** | A systemd unit file — a configuration block describing a service, mount, timer, or other system resource |
| **LLM** | Large Language Model — a neural network trained on text that can generate, summarize, and reason about language |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, repurposed for AI inference acceleration |
| **Ansible** | An agentless automation tool that uses SSH and YAML playbooks to configure remote machines without installing software on targets |
| **Control Plane** | The management layer that orchestrates and configures other nodes, as opposed to the data plane which handles actual workloads |
| **Raphael** | The homelab's operator-facing web UI and knowledge system, served from `ai-master` on port `8090` |
| **Inventory** | The `inventory.json` file listing all fleet nodes with their live addresses, hardware specs, and connection details |
| **Playbook** | An Ansible YAML file containing a sequence of tasks to automate configuration on target nodes |
| **x86_64** | The 64-bit instruction set architecture used by most desktop and server CPUs (Intel/AMD) |
| **aarch64** | The 64-bit ARM instruction set architecture, used by NVIDIA Jetson boards and other ARM-based systems |

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:52 PM EST.*
