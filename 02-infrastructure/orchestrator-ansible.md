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

The `lab-runner` tooling reads the cluster node registry and compares each node's **defined** roles and services against their **detected** counterparts. The logic is straightforward:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=control-plane, detected_roles=control-plane, future_roles=
```

This feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state before any provisioning action is taken.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Raphael skill definitions and tool bindings |

### Address Variable Convention

All node addresses use the `${INVENTORY.<hostname>.ip}` variable pattern, resolved at runtime from `inventory.json`. This eliminates stale IP references when hardware is swapped or readdressed.

### Tool Registry

The `lab-runner/tools/__init__.py` module maintains a `REGISTRY` dictionary of available tools. Each tool entry carries metadata including a description. The `build_system_prompt` function assembles these into the Raphael system prompt, sorted alphabetically, with optional filtering via the `only_tools` parameter. On import, `reload_registry()` is called to ensure the registry reflects the current filesystem state.

## Deployment & Wiring

### Execution Model

Ansible playbooks in `~/homelab-iac` are executed manually from `ai-master`. There is **no automatic halt** mechanism — the system never autonomously stops or restarts services. All changes flow through explicit playbook runs, ensuring the operator retains full control.

### Provisioning Flow

1. **Inventory resolution** — `inventory.json` is read to resolve hostnames to IPs.
2. **Profile loading** — `profile_infra.yaml` is parsed to determine role assignments and service mappings.
3. **Drift check** — `lab-runner` compares defined vs. detected state across all nodes.
4. **Playbook execution** — Targeted playbooks run against specific nodes based on role assignments.
5. **State reconciliation** — Post-run, drift status is re-evaluated and reported.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

### Integration with Raphael

The drift detection output is consumed by the Raphael control plane. When `build_system_prompt` is called, it includes the Cluster 3-State Architecture section with current node statuses, giving Raphael contextual awareness of which nodes are in sync and which require attention before any infrastructure changes are proposed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. No agent software needed on target machines. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual hardware configuration. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, improving accuracy and grounding. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio into written text, and vice versa. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, widely used for AI inference workloads. |
| **Drift** | A state mismatch where what a system *should* be configured as (defined) differs from what it *actually* is (detected). |
| **SYNCED** | The opposite of drift — defined and detected states match perfectly. |
| **3-State Model** | The homelab's convention of tracking each node's *defined* roles, *detected* roles, and *future* (planned) roles to manage transitions. |
| **Registry** | A Python dictionary mapping tool names to their metadata, used by `lab-runner` to build Raphael's system prompt. |
| **Playbook** | An Ansible file (YAML) containing a list of automation tasks to execute on target hosts. |
| **Control Plane** | The node responsible for orchestration and management — here, `ai-master` running Raphael and Ansible. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:00 PM EST.*
