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

### Core Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture reference |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** vs. **detected** state across two dimensions:

- **Roles** — what services a node is declared to run vs. what it actually runs.
- **Services** — declared service bindings vs. live service state.

When either dimension diverges, the node is flagged `DRIFT`. When both match, it is `SYNCED`. This check is performed programmatically:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster topology and any configuration drift.

### Dynamic Address Resolution

All playbooks and tooling reference nodes by **inventory variables** rather than literal IPs. The variable pattern is:

```
${INVENTORY.<hostname>.ip}
```

This means `inventory.json` is the single place to update when a node's address changes. No playbook, skill file, or architecture document needs manual editing.

### Raphael Control Plane Integration

The `lab-runner` tools module maintains a **registry** of available tools and skills. On initialization, `reload_registry()` loads all tool metadata, and `build_system_prompt()` assembles a structured prompt that includes:

1. Tool descriptions and capabilities.
2. Cluster 3-State architecture status (the drift report).

This ensures Raphael always operates with current infrastructure awareness.

---

## Deployment & Wiring

### Ansible Execution Model

The Ansible controller runs on `ai-master` from `~/homelab-iac`. Execution follows a **manual approval gate** — playbooks are never triggered automatically. This is a deliberate design choice: infrastructure changes require explicit human invocation of the relevant playbook.

### Deployment Flow

1. **Edit desired state** — update `profile_infra.yaml` or `inventory.json` to reflect intended changes.
2. **Review drift** — run the cluster state check to see current `DRIFT`/`SYNCED` status.
3. **Execute playbook** — manually invoke the Ansible playbook targeting affected nodes.
4. **Verify** — re-run drift detection to confirm nodes return to `SYNCED`.

### Key Design Constraints

- **No automatic halt** — the system never self-triggers infrastructure changes. All mutations are human-initiated.
- **Stateless controller** — `ai-master` runs Raphael's control plane but is not a workload target. Heavy inference and storage live on dedicated nodes.
- **Single source of truth** — `homelab-iac` is the canonical repository. Any configuration not reflected here is considered ephemeral or stale.

### Skill & Profile References

Skill definitions in `lab-runner/SKILLS.md` reference infrastructure profiles defined in `profile_infra.yaml`. This creates a tight coupling between what Raphael can do (skills) and what the infrastructure supports (profiles), ensuring the AI never attempts operations the cluster cannot fulfill.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using declarative YAML playbooks. |
| **DRIFT** | A status flag indicating that a node's *declared* configuration does not match its *actual* running state. Signals that changes have occurred outside the provisioning system. |
| **SYNCED** | A status flag indicating that a node's declared and detected states are in agreement. The node matches its intended configuration. |
| **Cluster 3-State Model** | The architecture pattern where each node is tracked across three dimensions: *defined roles* (what it should be), *detected roles* (what it is), and *future roles* (planned changes). |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a node to mount remote directories as local filesystems. Used by `orin-nano` for shared storage. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents from a vector store before generating a response, improving accuracy. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services for converting audio to text and text to audio, respectively. Hosted on `orin-nano`. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference workloads. |
| **Playbook** | An Ansible file (YAML) that defines a set of tasks to execute on target hosts. The atomic unit of automation in this homelab. |
| **Inventory** | The Ansible configuration that maps hostnames to connection details (IPs, credentials). In this lab, stored as `inventory.json`. |
| **Registry** | The internal catalog of available tools and skills that Raphael can invoke, loaded at startup via `reload_registry()`. |
| **Drift Detection** | The automated comparison of declared vs. actual node state, used to identify configuration divergence before it causes failures. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:00 AM EST.*
