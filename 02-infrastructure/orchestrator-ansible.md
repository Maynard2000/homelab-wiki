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

## Configuration & Components

### Drift Detection Logic

The `lab-runner` tooling reads the cluster node registry and compares each node's **defined roles** and **defined services** against their **detected** counterparts. The logic is straightforward:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state before any provisioning action is taken.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection vars |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection & registry loader |
| `lab-runner/SKILLS.md` | Skill definitions referencing infra profiles |

### Dynamic Address Resolution

Addresses are never hardcoded. Playbooks reference variables like `${INVENTORY.ai-master.ip}` which resolve at runtime from `inventory.json`. This means IP changes (DHCP renewals, re-addressing) require only a single update to the inventory file — all playbooks, role assignments, and service references update automatically.

### Stateless Controller Design

The `ai-master` node runs `raphael-web` (the Raphael control plane) and holds the `homelab-iac` repository, but is deliberately kept free of heavy workloads. This ensures the Ansible controller remains responsive and the control plane is never starved of resources during provisioning runs.

## Deployment & Wiring

### Execution Model

Provisioning follows a strict **approval-gated** workflow:

1. **Detect** — `lab-runner` reads the node registry, computes drift status per node.
2. **Report** — Drift status is injected into the Raphael system prompt for AI awareness.
3. **Plan** — Raphael proposes changes; no automatic execution occurs.
4. **Approve** — The operator explicitly approves the Ansible playbook run.
5. **Execute** — Ansible applies changes to target nodes.

This model guarantees **no automatic halt** — the system never self-modifies. Every infrastructure change requires human-in-the-loop approval.

### Playbook Repository Structure

The `~/homelab-iac` repository on `ai-master` contains:

- **Playbooks** — top-level Ansible playbooks for each provisioning task.
- **Roles** — reusable Ansible roles mapped to node role slots.
- **Inventory** — `inventory.json` for host resolution.
- **Profiles** — `profile_infra.yaml` for role/service definitions.

### Integration with Raphael

The `lab-runner` Python package acts as the bridge between raw infrastructure state and the Raphael AI layer. It:

- Loads the node registry via `reload_registry()`.
- Builds system prompts with current cluster state via `build_system_prompt()`.
- Filters tools by availability via `only_tools` parameter.

This integration means Raphael always knows the current drift state before suggesting or executing provisioning actions.

### Operational Notes

- **No cron-based auto-provisioning** — all runs are manual or explicitly triggered.
- **Drift is informational** — `DRIFT` status triggers awareness, not automatic remediation.
- **Single controller** — only `ai-master` runs Ansible; no distributed execution.
- **NFS on `orin-nano`** — serves as the shared storage hub, referenced by other nodes during provisioning.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and provisioning servers using YAML-based playbooks. |
| **DRIFT** | Status flag indicating a node's defined roles/services differ from what's actually detected on the system. |
| **SYNCED** | Status flag indicating a node's defined and detected states match — no action needed. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing nodes to share storage over the network. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where responses are grounded in retrieved documents. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — audio conversion services running on `orin-nano`. |
| **GPU** | Graphics Processing Unit — specialized hardware used for fast AI inference workloads. |
| **Qdrant** | A vector database used for storing and searching embeddings in the RAG pipeline. |
| **Cluster 3-State Model** | Architecture pattern tracking each node's defined roles, detected roles, and future roles. |
| **Playbook** | An Ansible file containing ordered tasks to automate infrastructure configuration. |
| **Registry** | The Python data structure in `lab-runner` holding node configurations and tool metadata. |
| **Stateless Controller** | Design principle where the Ansible control node holds no persistent workload state. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to network devices. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:44 AM EST.*
