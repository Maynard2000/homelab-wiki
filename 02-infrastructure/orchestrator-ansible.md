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

The `lab-runner` tooling reads node configuration from `profile_infra.yaml` and compares each node's **defined** roles and services against its **detected** roles and services. The logic is straightforward:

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

This feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state. The tool registry (`REGISTRY`) is reloaded on demand via `reload_registry()`, and the system prompt can be filtered to specific tools via the `only_tools` parameter.

### Key Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection & system prompt builder |
| `lab-runner/SKILLS.md` | Skill definitions referencing infra profiles |

### Address Resolution

Addresses are never hardcoded. Playbooks and tools reference address variables like `${INVENTORY.ai-master.ip}`, which resolve at runtime from `inventory.json`. This ensures that if a node's IP changes, only the inventory file needs updating — no playbook edits required.

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Define** desired state in `profile_infra.yaml` (roles, services, profiles).
2. **Map** hostnames to IPs in `inventory.json`.
3. **Run** the relevant playbook from `~/homelab-iac` on the control plane.
4. **Verify** drift status — the `lab-runner` tooling reports `SYNCED` or `DRIFT` per node.

No automatic halt mechanism exists. If a playbook fails or a node drifts, the system continues operating and flags the discrepancy. Remediation requires explicit human approval and re-execution of the relevant playbook.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

### Integration with Raphael

The `lab-runner` Python package bridges Ansible-managed infrastructure state into the Raphael AI system. On startup, `reload_registry()` populates the tool registry. The `build_system_prompt()` function assembles context including the Cluster 3-State architecture summary, ensuring Raphael always has current knowledge of which nodes are `SYNCED` or `DRIFT`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. No agent software needed on target nodes — it connects over SSH. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure (servers, networks, services) through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where the model retrieves relevant documents from a vector database before generating a response, improving accuracy and grounding. |
| **NFS** | Network File System — a protocol that lets a machine share files over the network so other machines can mount and access them as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text (e.g., voice commands becoming text input). |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, widely used for AI inference and training workloads. |
| **ML** | Machine Learning — a branch of AI where systems learn patterns from data rather than following explicitly programmed rules. |
| **Drift** | A state mismatch between what infrastructure *should* be (defined) and what it *actually* is (detected). Indicates configuration has diverged from its intended state. |
| **SYNCED** | The opposite of drift — defined and detected states match, meaning the node is running exactly as intended. |
| **Cluster 3-State Model** | An architecture pattern where each node tracks three role states: *defined* (intended), *detected* (actual), and *future* (planned), enabling precise drift detection. |
| **Playbook** | An Ansible YAML file containing a list of tasks to execute on target nodes — the unit of automation in Ansible. |
| **Registry** | In the `lab-runner` context, a Python dictionary mapping tool names to their metadata (descriptions, handlers), used to build the AI system prompt dynamically. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:19 PM EST.*
