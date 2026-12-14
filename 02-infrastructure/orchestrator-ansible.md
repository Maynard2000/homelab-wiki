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

The `lab-runner` tooling reads the cluster state and compares each node's **defined roles/services** against **detected roles/services**. The logic is straightforward:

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

This feeds directly into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster health. The drift check covers both **roles** and **services** independently — a node can have matching roles but drifted services, and it will still flag `DRIFT`.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection & system prompt builder |
| `lab-runner/SKILLS.md` | Skill definitions referencing `profile_infra.yaml` |

### Dynamic Address Resolution

Addresses are never hardcoded. Playbooks and tools reference variables like `${INVENTORY.ai-master.ip}` which resolve at runtime from `inventory.json`. This means IP changes (DHCP renewals, re-addressing) require updating only the inventory file — no playbook edits needed.

### Raphael Control Plane Integration

The `lab-runner` module exposes a **tool registry** (`REGISTRY`) that maps tool names to metadata and descriptions. The `build_system_prompt()` function assembles available tools into a prompt string, optionally filtered by an `only_tools` parameter. This is how Raphael dynamically discovers and invokes provisioning capabilities — the AI doesn't guess at infrastructure state; it reads it from the same source of truth the playbooks use.

## Deployment & Wiring

### Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **human-in-the-loop** gate:

1. **State evaluation** — `lab-runner` reads `inventory.json` and `profile_infra.yaml`, computes drift status.
2. **Playbook authoring** — Changes are written as Ansible tasks/playbooks.
3. **Explicit approval** — Playbooks are run manually or via approved automation. No automatic halt or auto-remediation occurs.
4. **Verification** — Post-run, drift detection re-evaluates to confirm `SYNCED` state.

### Port & Service Mapping

Services are assigned per role slot in `profile_infra.yaml`. Key service bindings:

| Hostname | Service | Function |
|:---|:---|:---|
| `ai-master` | `raphael-web` | Raphael control plane UI/API |
| `orin-nano` | `raphael-router` | Fast triage routing |
| `orin-nano` | `raphael-stt` / `tts` | Speech-to-text / text-to-speech |
| `orin-nano` | `raphael-rag` | RAG pipeline + Qdrant vector DB |
| `maynard-Z170N-Gaming-5` | `llama-server` | Fast GPU inference (code/ops) |
| `agx-orin` | `llama-server` | Deep reasoning (high-context) |

### Playbook Repository Structure

The `homelab-iac` repo lives at `~/homelab-iac` on `ai-master`. It contains:

- **Playbooks** — Ansible YAML for provisioning each node's role.
- **`inventory.json`** — The single inventory source (no separate host_vars per node).
- **`profile_infra.yaml`** — Infrastructure profile definitions that playbooks consume.

The repo is the **single source of truth** — if it's not in `homelab-iac`, it doesn't exist in the provisioning model. Ad-hoc changes made directly on nodes will show up as `DRIFT` on the next evaluation cycle.

### NFS & Storage Wiring

`orin-nano` serves as the NFS server for the cluster, providing shared storage. This is part of its **Sensory & RAG Hub** role — it handles data-intensive services (Qdrant vector database, OtterWiki) that require persistent, accessible storage across nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using YAML-based playbooks. No agent needed on target machines — it connects via SSH. |
| **IaC** | *Infrastructure as Code* — the practice of managing infrastructure (servers, networks, services) through code and config files rather than manual setup. |
| **RAG** | *Retrieval-Augmented Generation* — a technique where an AI model retrieves relevant documents from a database before generating a response, improving accuracy. |
| **NFS** | *Network File System* — a protocol that lets one machine share folders over the network so other machines can read/write them as if local. |
| **Drift** | When the actual state of a server differs from what's defined in configuration. `DRIFT` means "something changed without approval." |
| **SYNCED** | The opposite of drift — the server's actual state matches the defined configuration perfectly. |
| **Cluster 3-State Model** | A tracking system where each node has three role states: *defined* (what it should be), *detected* (what it actually is), and *future* (planned changes). |
| **GPU Inference** | Running an AI model on a graphics card to generate responses. "Bare-metal" means running directly on hardware, not inside a VM or container. |
| **Qdrant** | A specialized database for storing and searching vector embeddings — the numerical representations RAG uses to find relevant documents. |
| **STT / TTS** | *Speech-to-Text* (converting spoken audio to written text) and

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:34 AM EST.*
