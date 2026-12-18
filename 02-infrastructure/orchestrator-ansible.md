# Orchestrator Ansible & Provisioning Roles

## Purpose & Architecture

The homelab's provisioning layer is driven by **Ansible**, orchestrated from the control plane node `ai-master` (`~/homelab-iac`). This repository serves as the single source of truth for infrastructure state across all cluster nodes. The architecture follows a **Cluster 3-State model**: every node is evaluated for **defined roles**, **detected roles**, and **future roles**, with drift flagged as `DRIFT` when defined and detected states diverge, or `SYNCED` when they match.

The Ansible controller on `ai-master` is intentionally **stateless** — it hosts the Raphael control plane (`raphael-web`) and the `homelab-iac` playbook repository, but does not itself serve as a target for heavy workloads. All live addresses and hardware specs resolve dynamically from two key files:

- **`inventory.json`** — maps hostnames to IP addresses and connection details.
- **`profile_infra.yaml`** — defines role slots, service assignments, and infrastructure profiles.

This dynamic resolution means no hardcoded IPs or stale references exist in playbooks. The system is designed so that **no automatic halt** ever occurs — changes require explicit Ansible playbook approval before execution.

### Node Role Slots

| Node / Role Slot | Active Hostname | Primary Responsibilities |
|:---|:---|:---|
| Control Plane | `ai-master` | Raphael control plane (`raphael-web`), Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Router (`raphael-router`), STT/TTS, Qdrant, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) |
| Tier-2 Deep Strategist | `agx-orin` | Deep reasoning, RAG mirror, vision/ML offload |

Each node's address is resolved via inventory variables (e.g., `${INVENTORY.ai-master.ip}`), ensuring that IP changes propagate automatically without playbook edits.

---

## Configuration & Components

### Cluster 3-State Drift Detection

The `lab-runner` tooling reads node configuration from the inventory and evaluates each node's role state programmatically. For every host, the system compares:

- **`roles.defined`** — what the profile declares the node should be running.
- **`roles.detected`** — what is actually observed on the node at runtime.
- **`roles.future`** — planned or upcoming role assignments.

If `roles.defined` does not match `roles.detected`, or if `services.defined` diverges from `services.detected`, the node is flagged as `DRIFT`. When all defined and detected states align, the node reports `SYNCED`. This check runs as part of the system prompt builder in `lab-runner/tools/__init__.py`, producing a structured status block like:

```
- ai-master [SYNCED]: defined_roles=control-plane, detected_roles=control-plane, future_roles=
```

This gives Raphael real-time awareness of infrastructure health without manual inspection.

### Key Files

| File | Location | Purpose |
|:---|:---|:---|
| `inventory.json` | `~/homelab-iac` | Host-to-IP mapping, connection vars |
| `profile_infra.yaml` | `~/homelab-iac` | Role slots, service assignments |
| `ARCHITECTURE.md` | `~/homelab-iac` | Canonical architecture reference |
| `__init__.py` | `lab-runner/tools/` | Drift detection & prompt builder |
| `SKILLS.md` | `lab-runner/` | Skill definitions referencing infra |

### Service Assignments by Node

The `orin-nano` node carries the densest service load: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS exports. The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) each run `llama-server` but at different tiers — Tier-1 for fast code/ops tasks, Tier-2 for high-context deep reasoning with vision/ML offload capabilities.

---

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Define** — Update `profile_infra.yaml` with desired role/service state.
2. **Inventory** — `inventory.json` resolves hostnames to live IPs and SSH connection details.
3. **Execute** — Run the relevant playbook; Ansible connects to target nodes and applies changes.
4. **Verify** — Drift detection in `lab-runner` confirms `SYNCED` state post-deployment.

No playbook runs automatically. Every execution requires explicit approval, preventing unintended infrastructure mutations.

### Connection & Address Resolution

Nodes are never referenced by hardcoded IP. Instead, playbooks use variable interpolation:

```yaml
host: "{{ INVENTORY.orin-nano.ip }}"
```

This means if a node's IP changes (DHCP renewal, network reconfiguration), only `inventory.json` needs updating — all playbooks and role references remain valid.

### Drift Detection Integration

The drift detection logic in `lab-runner/tools/__init__.py` iterates over all nodes in the inventory, extracts their `roles` and `services` dictionaries, and performs a simple equality check. This runs during system prompt construction, meaning Raphael always has current infrastructure state available when responding to queries or planning actions.

### Safety Guarantees

- **No automatic halt** — The system never stops itself; it flags drift but requires human or explicit playbook intervention to reconcile.
- **Stateless controller** — `ai-master` runs no heavy workloads, reducing blast radius if the control plane needs rebooting.
- **Dynamic resolution** — Eliminates stale references that could cause playbooks to target wrong hosts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and deploys software across multiple machines using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's actual running state does not match its declared/intended state. |
| **SYNCED** | A status flag confirming that a node's detected state matches its defined state — no action needed. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before generating a response, improving accuracy. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio to written text, and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG retrieval. |
| **Cluster 3-State Model** | The pattern of tracking each node's *defined* role (intended), *detected* role (actual), and *future* role (planned) to identify drift. |
| **Playbook** | An Ansible YAML file containing a list of tasks/roles to execute on target hosts. |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running user workloads. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:08 AM EST.*
