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

The endpoint block is registered (`registered: true`) and resolves dynamically from `inventory.json`. SSH access from `ai-master` to other fleet nodes is the mechanism by which Ansible playbooks are dispatched.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined, detected, or planned for this node.

### Loaded Models

```
loaded_models: []
```

The empty model list is intentional. `ai-master` is not an inference node. Model serving is handled by:

- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` (GTX 1080 Ti)
- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (Jetson AGX Orin)

## Deployment & Wiring

### Systemd Unit

The `raphael-web.service` unit is the sole systemd-managed service on `ai-master`. It is declared `enabled` (starts on boot) and confirmed `running` in the detected state. The unit file itself lives outside the IaC repo; `profile_infra.yaml` tracks its intent and observed state.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repo (`~/homelab-iac`) contains:

- **`profile_infra.yaml`** — declarative node profiles with defined/detected/future state semantics
- **`inventory.json`** — live addresses, specs, and variable interpolation source
- **`ARCHITECTURE.md`** — fleet topology documentation

The `state_semantics` in `profile_infra.yaml` define three layers:

| Layer | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

Drift is calculated by comparing `defined` against `detected`. For `ai-master`, drift is **none** — the node is fully converged.

### Port Map

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (operator browser) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (Ansible dispatch) |

No outbound service ports are defined — `ai-master` does not expose APIs or inference endpoints. It consumes inference from `maynard-Z170N-Gaming-5` and `agx-orin` as a client, not a server.

### Fleet Position

```
ai-master (control-plane, orchestrator)
  ├── dispatches playbooks → agx-orin, maynard-Z170N-Gaming-5, orin-nano, pihole
  ├── hosts raphael-web :8090 (operator dashboard)
  └── no GPU, no models, no inference
```

`ai-master` is the single pane of glass. If it goes down, the fleet continues running (services are systemd-managed on each node independently), but no new configuration changes can be deployed until it is restored.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage remote machines over SSH. |
| **Control plane** | The management layer of a system — the part that decides *what* should run and *where*, as opposed to the data/compute plane that actually does the work. |
| **Drift** | The difference between what you *declared* should be running (`defined`) and what is *actually* running (`detected`). Zero drift means perfect convergence. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`), as opposed to a bare hostname or raw IP. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI model inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files (YAML, JSON) rather than manual configuration. |
| **Orchestrator** | The node or tool that coordinates and dispatches tasks to other nodes. On this homelab, `ai-master` orchestrates via Ansible. |
| **Playbook** | An Ansible YAML file that describes a set of tasks to run on target machines — the unit of automation. |
| **RAM** | Random Access Memory — the working memory of a machine. Resolved dynamically from `inventory.json`. |
| **Raphael** | The custom web UI and RAG (Retrieval-Augmented Generation) system built for this homelab. The web component runs on `ai-master:8090`. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model's response is grounded in retrieved documents, reducing hallucination. |
| **SSH** | Secure Shell — the encrypted protocol used for remote terminal access and the transport layer Ansible uses to reach fleet nodes. |
| **Systemd** | The init system and service manager on most modern Linux distributions. Manages service lifecycle (start, stop, enable on boot). |
| **Unit** | In systemd, a unit is a single managed resource — a service, mount, timer, etc. `

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:24 AM EST.*
