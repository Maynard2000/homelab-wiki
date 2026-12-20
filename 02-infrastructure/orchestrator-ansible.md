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

The `lab-runner` tooling reads node configuration and compares **defined** vs. **detected** roles and services. The logic is straightforward:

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

This feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Skill definitions referencing infra profiles |

### Role Slot Details

- **`ai-master`** — Stateless control plane. Runs `raphael-web` and serves as the Ansible controller. No heavy workloads.
- **`orin-nano`** — The sensory hub. Hosts `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS shares.
- **`maynard-Z170N-Gaming-5`** — Tier-1 fast tactician. Runs `llama-server` for bare-metal GPU inference on fast code and ops tasks.
- **`agx-orin`** — Tier-2 deep strategist. Runs `llama-server` for high-context deep reasoning, mirrors Qdrant/RAG, and handles vision/ML offload.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook runs from `ai-master`. The design principle is **no automatic halt** — the system never self-modifies. Every infrastructure change requires a human to trigger the playbook, review the diff, and approve execution.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than hardcoded IPs:

```yaml
host: "${INVENTORY.orin-nano.ip}"
```

This means if a node's IP changes (DHCP renewal, network reconfiguration), only `inventory.json` needs updating — all playbooks and role assignments continue to resolve correctly.

### Drift Monitoring Integration

The `lab-runner` tools package (`tools/__init__.py`) loads the node registry via `reload_registry()` and builds system prompts that include the Cluster 3-State architecture summary. This allows Raphael to detect and report drift during conversations, flagging when a node's detected state diverges from its defined role assignment.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- Playbooks for each role slot's provisioning
- Role definitions aligned with `profile_infra.yaml`
- Inventory configuration in `inventory.json`
- Architecture documentation in `ARCHITECTURE.md`

The repository is the **single source of truth** — any manual changes to nodes that aren't reflected in the repo will show as `DRIFT` on the next evaluation cycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **DRIFT** | Status flag indicating a node's defined role/state doesn't match what's actually detected on the system. |
| **SYNCED** | Status flag indicating a node's defined and detected states match — no divergence. |
| **NFS** | Network File System — a protocol for sharing files over a network between machines. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like ML inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Cluster 3-State Model** | The architecture pattern where each node tracks defined roles, detected roles, and future roles to enable drift detection. |
| **Control Plane** | The node responsible for orchestration and management, not running heavy workloads itself. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute against target hosts. |
| **Registry** | The in-memory collection of loaded node configurations used by `lab-runner` tools. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:47 AM EST.*
