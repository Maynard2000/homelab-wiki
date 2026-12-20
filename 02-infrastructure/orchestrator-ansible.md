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

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the `profile_infra.yaml` declares a node *should* be running.
2. **Detected Roles** — what the node is *actually* running (gathered via Ansible facts or runtime probes).
3. **Future Roles** — planned or staged role assignments not yet active.

The `lab-runner` tooling compares defined vs. detected roles and services programmatically. When `r.get("defined") != r.get("detected")` or `s.get("defined") != s.get("detected")`, the node is flagged `DRIFT`. Otherwise it reports `SYNCED`. This comparison is embedded in the system prompt builder, meaning Raphael's own context window always reflects current cluster state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Raphael skill definitions and tool bindings |

### Service Assignments by Node

- **`ai-master`**: `raphael-web` (control plane UI/API), Ansible controller role.
- **`orin-nano`**: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (voice I/O), Qdrant vector store, `raphael-rag`, OtterWiki, NFS exports.
- **`maynard-Z170N-Gaming-5`**: `llama-server` for fast code & ops tasks (Tier-1 inference).
- **`agx-orin`**: `llama-server` for high-context deep reasoning, Qdrant/RAG mirror, vision/ML offload.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy — the cluster never self-suspends or blocks on failed states without human intervention. This means:

- Playbooks are run manually or via scheduled CI triggers.
- Drift detection is informational; it surfaces in Raphael's context but does not trigger automated remediation.
- Role changes require editing `profile_infra.yaml` followed by a playbook run to reconcile.

### Address Resolution

Nodes are never referenced by hardcoded IP. Instead, playbooks and tools use inventory variable syntax:

```
${INVENTORY.<hostname>.ip}
```

This resolves at runtime from `inventory.json`, making the system resilient to DHCP changes or network reconfiguration.

### Integration with Raphael's Context

The `lab-runner/tools/__init__.py` module reads node configuration at prompt-build time, generating a **Cluster 3-State Architecture** section that Raphael includes in its system prompt. This ensures the AI assistant always has awareness of current cluster topology and drift status without requiring manual updates.

### Workflow Summary

1. Edit `profile_infra.yaml` to declare desired state.
2. Update `inventory.json` if node addresses change.
3. Run Ansible playbook from `ai-master` to apply changes.
4. Drift detection reports `SYNCED` or `DRIFT` per node.
5. Raphael's context auto-refreshes with current state on next prompt build.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **Drift** | A state mismatch between what is declared (defined) and what is actually running (detected) on a node. |
| **SYNCED** | Status indicating defined and detected states match — no action needed. |
| **Playbook** | An Ansible file containing ordered tasks to automate configuration or deployment. |
| **Inventory** | Ansible's record of target hosts, their addresses, and connection parameters. |
| **Control Plane** | The node responsible for orchestration, decision-making, and coordination — not heavy data processing. |
| **Tier-1 / Tier-2** | Inference tiers: Tier-1 optimizes for speed (fast responses), Tier-2 optimizes for depth (complex reasoning). |

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:53 PM EST.*
