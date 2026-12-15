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

All address and identity fields resolve at render time from `inventory.json`. The node is fully registered in the inventory and reachable by the orchestrator.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service declared on this node, reinforcing its role as a lightweight management endpoint rather than a workload host.

### Model Workloads

`loaded_models: []` — no models are loaded. This is by design. The node's `accelerator: none` field confirms it lacks GPU hardware for inference. All LLM and embedding workloads are delegated to:

- **`agx-orin`** — runs `llama-server` on port `8080` with `Qwen4-35B-A3B-UD-IQ4_XS` (currently unreachable; drift present)
- **`maynard-Z170N-Gaming-5`** — runs `llama-server` on port `8080` with `qwen2.5-coder-7b` (active, no drift)

## Deployment & Wiring

### Systemd Unit

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts on boot. The detected state confirms it is currently `running` on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

### State Semantics

The homelab uses a three-state model across all nodes:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

For `ai-master`, all three states align — `defined: active`, `detected: active`, `future: active` — yielding `drift: none`. This is the cleanest state in the fleet and contrasts with `agx-orin`, which shows `drift: present` (defined as active but detected as unreachable).

### Network Topology

`ai-master` communicates with the fleet over SSH. Its own SSH port is resolved from inventory. It does not expose inference ports (no `8080` llama-server, no `6333` Qdrant, no `8002` Raphael RAG). The only inbound service port is `8090` for the web UI.

### Drift Monitoring

Drift is calculated by comparing `defined` vs. `detected` states. The `future` state is explicitly excluded from drift calculations. For `ai-master`, the absence of drift means the node is operating exactly as declared — no rogue services, no missing roles, no unexpected state changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.lan`) |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, commonly used for AI inference |
| **LLM** | Large Language Model — AI models trained on massive text corpora to generate and reason about language |
| **RAG** | Retrieval-Augmented Generation — technique where an LLM fetches relevant documents before answering, improving accuracy |
| **Drift** | Mismatch between declared intent (`defined`) and observed reality (`detected`) — signals misconfiguration or failure |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages how services start, stop, and restart |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage multiple machines from a central control node |
| **Control Plane** | The management layer that orchestrates and monitors other nodes, as opposed to running user workloads |
| **Orchestrator** | The role responsible for coordinating deployment and configuration across a fleet of machines |
| **Inventory** | A structured record (typically JSON) of all known hosts, their addresses, specs, and roles |
| **Schema** | A formal structure defining what fields a file must contain and their expected types |
| **Port** | A numbered network endpoint (e.g., `8090`) where a service listens for incoming connections |
| **UD** | Unsloth Dynamic — a quantization method that selectively compresses model layers for efficiency |
| **IQ4_XS** | A specific quantization format (4-bit, extra-small) that reduces model size at the cost of some precision |
| **GGUF** | A file format for storing quantized LLM weights, commonly used with llama.cpp-based servers |
| **Qdrant** | A vector database used to store and search embeddings for RAG pipelines |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:46 AM EST.*
