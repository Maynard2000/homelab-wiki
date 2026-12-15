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

This feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state. When drift is detected, the system surfaces it — but **never auto-remediates**. A human must approve and run the relevant Ansible playbook.

### Key Files & Their Roles

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection vars |
| `profile_infra.yaml` | Role slots, service defs, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture reference |
| `lab-runner/tools/__init__.py` | Drift detection & prompt builder |
| `lab-runner/SKILLS.md` | Skill definitions referencing infra |

### Dynamic Address Resolution

Addresses are never hardcoded. Playbooks and tools reference variables like `${INVENTORY.ai-master.ip}` which resolve at runtime from `inventory.json`. This means IP changes (DHCP renewals, re-addressing) require updating only one file — no playbook surgery needed.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

## Deployment & Wiring

### Ansible Execution Model

The Ansible controller runs exclusively on `ai-master`. Playbooks in `~/homelab-iac` target nodes listed in `inventory.json`. The execution philosophy is **approval-gated**:

1. **Detect** — `lab-runner` reads `profile_infra.yaml` and flags drift.
2. **Report** — Drift status is surfaced in Raphael's system prompt and logs.
3. **Approve** — Operator reviews and decides whether to act.
4. **Execute** — Operator runs the relevant Ansible playbook manually.

No automatic halt or auto-remediation is wired in. This is a deliberate design choice to prevent runaway automation from destabilizing the cluster.

### Playbook Repository Structure

The `homelab-iac` repo lives at `~/homelab-iac` on `ai-master`. It contains:

- **Playbooks** — target-specific or role-specific Ansible scripts.
- **`inventory.json`** — the single source for host connectivity.
- **`profile_infra.yaml`** — the single source for role/service definitions.
- **`ARCHITECTURE.md`** — living documentation of the cluster design.

### Integration with Raphael

The `lab-runner` Python package imports node data and builds structured context for Raphael's system prompt. The `build_system_prompt()` function assembles tool descriptions and cluster state into a prompt that Raphael uses for situational awareness. This creates a feedback loop: Ansible defines state → drift detection reads state → Raphael reasons about state → operator acts via Ansible.

### No Systemd or Port Wiring at This Layer

The provisioning layer itself does not manage systemd units or port bindings directly — those are handled by role-specific playbooks and service configurations on each target node. The orchestrator layer is concerned only with **what roles exist where** and **whether reality matches the plan**.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers via version-controlled files rather than manual setup. |
| **DRIFT** | A flag indicating that a node's actual state differs from its defined/intended state. |
| **SYNCED** | A flag indicating that a node's actual state matches its defined/intended state. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI fetches relevant documents before answering. |
| **NFS** | Network File System — a protocol for sharing files over a network between machines. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **GPU** | Graphics Processing Unit — a specialized chip used for parallel computation (AI inference). |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **Systemd** | The init system and service manager on most Linux distributions. |
| **Playbook** | An Ansible script (YAML) that describes configuration steps to apply to target hosts. |
| **Inventory** | An Ansible concept — a list of managed hosts and their connection details. |
| **Cluster 3-State Model** | Tracking each node's *defined* roles (plan), *detected* roles (reality), and *future* roles (roadmap). |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:59 AM EST.*
