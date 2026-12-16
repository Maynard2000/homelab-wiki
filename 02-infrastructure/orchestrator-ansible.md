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

The `lab-runner` tooling reads node configuration from `profile_infra.yaml` and evaluates each node's role state programmatically. For every host, the system compares:

- **`roles.defined`** — what the profile says the node *should* be running.
- **`roles.detected`** — what the node is *actually* running.
- **`roles.future`** — planned or upcoming role assignments.

If `roles.defined` does not match `roles.detected`, or if `services.defined` diverges from `services.detected`, the node is flagged as `DRIFT`. Otherwise it is marked `SYNCED`. This check runs as part of the system prompt builder in `lab-runner/tools/__init__.py`, producing a structured status report like:

```
- ai-master [SYNCED]: defined_roles=control-plane, detected_roles=control-plane, future_roles=
```

This gives Raphael real-time awareness of infrastructure state without requiring manual inspection.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Skill definitions referencing infra profiles |

### Service Assignments by Node

The `orin-nano` node carries the densest service load: it runs `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS exports. The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) each run `llama-server` but at different tiers — Tier-1 for fast code/ops tasks, Tier-2 for high-context deep reasoning with vision/ML offload capabilities.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook runs from `ai-master`. The design principle is **no automatic halt** — the system never stops itself; instead, changes are gated behind playbook approval. This means:

1. **Edit** the desired state in `profile_infra.yaml` or `inventory.json`.
2. **Commit** changes to the `homelab-iac` repository.
3. **Run** the relevant Ansible playbook to reconcile actual state with defined state.
4. **Verify** drift status via the 3-State check (now showing `SYNCED`).

### Address Resolution

No playbooks contain hardcoded IPs. All references use inventory variable syntax:

```yaml
${INVENTORY.orin-nano.ip}
${INVENTORY.agx-orin.ip}
${INVENTORY.maynard-Z170N-Gaming-5.ip}
```

This pattern ensures that if a node's IP changes (DHCP renewal, network reconfiguration), only `inventory.json` needs updating — all playbooks and role definitions automatically pick up the new address.

### Integration with Raphael Control Plane

The `lab-runner` system prompt builder (`build_system_prompt()`) ingests the Cluster 3-State report alongside registered tools and skills. This means Raphael always has current infrastructure awareness when responding to queries or executing tool-based actions. The `SKILLS.md` file references `profile_infra.yaml` for skill-to-node mapping, closing the loop between provisioning state and AI-driven operations.

### Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- Playbooks for each node's provisioning
- Role definitions (Ansible roles)
- Inventory and profile files
- Architecture documentation (`ARCHITECTURE.md`)

This is the single authoritative source — any manual changes to nodes that aren't reflected back into the repository will show as `DRIFT` on the next evaluation cycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for provisioning and configuration management. Uses YAML-based playbooks to define desired system state. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where responses are grounded in retrieved documents from a vector store. |
| **NFS** | Network File System — a protocol allowing nodes to share file directories over the network. |
| **STT/TTS** | Speech-to-Text / Text-to-Speech — audio processing services for voice interaction. |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, used here for AI inference. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **YAML** | Yet Another Markup Language — a human-readable data serialization format used in Ansible configs. |
| **DRIFT** | A status flag indicating that a node's actual state differs from its defined (desired) state. |
| **SYNCED** | A status flag indicating that a node's actual state matches its defined state. |
| **3-State Model** | The architecture pattern of tracking defined, detected, and future roles per node to detect configuration drift. |
| **Playbook** | An Ansible file containing ordered tasks that define how to configure or provision a system. |
| **Control Plane** | The node responsible for orchestration and management rather than workload execution. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:13 PM EST.*
