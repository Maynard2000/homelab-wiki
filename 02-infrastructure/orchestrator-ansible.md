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

The provisioning system evaluates each node against three role dimensions:

1. **Defined roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected roles** — what the node *is actually* running (gathered at runtime).
3. **Future roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. When all match, it's `SYNCED`. This logic is implemented in the `lab-runner` tooling:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node's status line includes all three states, giving a complete picture of infrastructure health at a glance.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Skill definitions referencing infra profiles |

### Service Assignments by Node

- **`ai-master`** — `raphael-web` (Raphael control plane), Ansible controller role.
- **`orin-nano`** — `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` + Qdrant (vector search), OtterWiki, NFS exports.
- **`maynard-Z170N-Gaming-5`** — `llama-server` for fast code & ops tasks (Tier-1 GPU inference).
- **`agx-orin`** — `llama-server` for high-context deep reasoning, Qdrant/RAG mirror, vision/ML offload.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no automatic halt** policy — meaning the provisioning pipeline will never stop itself mid-execution. If a change is needed, it must be explicitly approved and triggered via playbook invocation.

### Dynamic Address Resolution

Rather than hardcoding IPs in playbooks, all node references use inventory variable syntax:

```
${INVENTORY.<hostname>.ip}
```

This pattern ensures that if a node's IP changes (e.g., DHCP renewal), updating `inventory.json` alone propagates the change across all playbooks and role assignments. No playbook edits required.

### Playbook Repository Structure

The `~/homelab-iac` repository on `ai-master` contains:

- Playbooks for each role slot's configuration
- Role definitions that map to `profile_infra.yaml` entries
- Inventory files (`inventory.json`) for host resolution

### Drift Monitoring Integration

The `lab-runner` tooling reads node configuration and produces status reports showing each node's drift state. This integrates with the Raphael control plane to surface infrastructure health without requiring manual inspection of individual nodes.

### Deployment Flow

1. Update `profile_infra.yaml` with desired role/service changes.
2. Update `inventory.json` if addresses have changed.
3. Run the relevant Ansible playbook from `ai-master`.
4. Post-run, drift detection confirms `SYNCED` state across all nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuration management, application deployment, and orchestration. Uses YAML-based playbooks. |
| **NFS** | Network File System — a protocol allowing a node to mount remote directories as local filesystems. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector store before generating a response. |
| **STT** | Speech-to-Text — converting audio input into written text (e.g., voice commands). |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for ML inference. |
| **ML** | Machine Learning — computational models that learn patterns from data. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Drift** | A state where a node's actual configuration diverges from its intended/defined configuration. |
| **SYNCED** | A state where a node's detected configuration matches its defined configuration — no drift. |
| **Cluster 3-State Model** | The evaluation framework tracking defined roles, detected roles, and future roles per node. |
| **Inventory** | In Ansible, the file (JSON or YAML) that lists target hosts and their connection parameters. |
| **Playbook** | An Ansible file containing ordered tasks/roles to execute on target hosts. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **LLM** | Large Language Model — a neural network trained on text data capable of generation, reasoning, and comprehension. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:38 PM EST.*
