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

The `lab-runner` tooling reads node configuration from `profile_infra.yaml` and compares each node's **defined** roles and services against its **detected** roles and services. The comparison is straightforward:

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

This feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state. The drift report is generated dynamically — no manual reconciliation is needed.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection & system prompt builder |

### Address Resolution

All node addresses use variable interpolation rather than hardcoded values. For example, `ai-master` resolves via `${INVENTORY.ai-master.ip}`. This pattern applies uniformly across all four nodes, ensuring that IP changes propagate from `inventory.json` without playbook edits.

### Raphael Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web` |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller runs on `ai-master` from the `~/homelab-iac` directory. Playbooks target nodes listed in `inventory.json`. Because the controller is stateless, redeployment or recovery only requires the `homelab-iac` repo and `inventory.json` — no local state files to preserve.

### Execution Model

Changes to infrastructure are applied through **explicit Ansible playbook runs**. The system enforces a no-automatic-halt policy: if drift is detected, the system flags it but does not self-correct. An operator must review the drift report and manually trigger the appropriate playbook to reconcile.

### Drift Report Integration

The `lab-runner` tooling integrates drift detection into the Raphael AI's system prompt via `build_system_prompt()`. This means every AI interaction has current cluster state context, enabling the AI to reason about infrastructure changes, suggest playbooks, or flag inconsistencies during conversation.

### Playbook Workflow

1. **Define** desired state in `profile_infra.yaml` (roles, services).
2. **Detect** actual state on each node via Ansible facts gathering.
3. **Compare** defined vs. detected — output `DRIFT` or `SYNCED`.
4. **Review** drift report (surfaced through `lab-runner`).
5. **Apply** corrective playbook manually after approval.

This human-in-the-loop model prevents unintended configuration changes while keeping the AI informed of real infrastructure state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages remote servers using declarative YAML playbooks. No agent software needed on targets. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual hardware configuration. |
| **DRIFT** | A status flag meaning a node's *defined* configuration (what it should be) doesn't match its *detected* configuration (what it actually is). Signals that manual reconciliation is needed. |
| **SYNCED** | A status flag meaning a node's defined and detected configurations match — everything is as expected. |
| **Cluster 3-State Model** | The pattern of tracking each node across three dimensions: *defined roles* (intended), *detected roles* (actual), and *future roles* (planned). |
| **Raphael** | The AI assistant system running across the homelab, with components like `raphael-web`, `raphael-router`, `raphael-stt`, `raphael-tts`, and `raphael-rag`. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents from a vector database before generating a response, improving accuracy. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings (numerical representations of text/images) for RAG. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT / TTS** | Speech-to-Text (converting spoken audio to written text) and Text-to-Speech (converting written text to spoken audio). |
| **`llama-server`** | The inference server running LLM (Large Language Model) workloads on GPU hardware. |
| **`inventory.json`** | The Ansible inventory file mapping hostnames to IP addresses and SSH connection parameters. |
| **`profile_infra.yaml`** | The YAML file defining each node's role slots, assigned services, and infrastructure profile. |
| **`lab-runner`** | A Python tool that reads cluster state, detects drift, and builds system prompts for the Raphael AI. |
| **Stateless** | A design principle where a system retains no session or configuration data between operations — making it easy to rebuild or replace. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:32 AM EST.*
