# Node Deep-Dive: ai-master

## Overview

`ai-master` is the homelab's **control plane and Ansible orchestrator**. It is a compact Lenovo ThinkCentre that runs no GPU workloads and hosts no inference models. Instead, it coordinates configuration management across every other node and serves the Raphael web interface—the lab's operational dashboard.

---

## Hardware Profile

| Component | Detail |
|-----------|--------|
| Node | `ai-master` (`192.168.1.102`) |
| Model | Lenovo ThinkCentre 10T8S2BC00, x86_64 |
| CPU | Intel Core i5-8500T @ 2.10 GHz (6 cores, 6 threads) |
| RAM | 16 GB DDR4-2666 (1 of 2 slots populated; 32 GB max) |
| Storage | 238.5 GB Lenovo NVMe SSD (`nvme0n1`) |
| GPU | Intel UHD Graphics 630 (integrated, no discrete GPU) |
| Network | Intel I219-V Gigabit Ethernet (`eno1`, 1000 Mb/s) |
| BIOS | LENOVO M1UKT28A (2019-02-18) |

**Key takeaway:** This is a low-power, fanless-class box with no CUDA capability. It is deliberately kept off the inference path and used exclusively for orchestration and control tasks.

---

## Roles

| Role | Status |
|------|--------|
| `control-plane` | Defined & Detected |
| `ansible-orchestrator` | Defined & Detected |

No future roles are planned. The node's job is singular: manage the rest of the lab.

---

## Services

### raphael-web

| Property | Value |
|----------|-------|
| Port | `8090` |
| Systemd Unit | `raphael-web.service` |
| State | Enabled & Running |

This is the **Raphael web interface**—the primary UI for interacting with the homelab. It is a user-space service running under the `maynard` account.

---

## Deployment: What Gets Installed

The Ansible playbook `playbooks/ai-master.yml` provisions the node in two phases:

### Phase 1 — Control-Plane Packages

Installed via `apt`:

- **ansible** — the orchestration engine itself; used to push playbooks to every other node
- **git** — version-control client for pulling/pushing the `homelab-iac` repository
- **python3** and supporting libraries — runtime dependencies for Ansible modules and Raphael tooling

### Phase 2 — Raphael Web Service

The `raphael-web.service` systemd unit is installed and enabled. It binds to port **8090** and serves the Raphael dashboard—a lightweight web application that provides:

- A chat interface for interacting with the AI stack
- Visibility into node health, loaded models, and service status
- Tool invocation routing (delegating inference to `maynard-Z170N-Gaming-5` and `agx-orin`)

---

## How It Is Wired Together

### Data Flow

```
User Browser
    │
    ▼
ai-master:8090 (raphael-web)
    │
    ├──► maynard-Z170N-Gaming-5:8080 (Tier-1 fast inference)
    ├──► agx-orin:8080 (Tier-2 deep reasoning)
    └──► orin-nano:8002 (RAG retrieval / OtterWiki)
```

`ai-master` never runs a model locally. It acts as a **reverse proxy and orchestrator**: incoming requests hit `raphael-web`, which routes inference calls to the appropriate GPU node based on task complexity.

### Configuration Management

The `homelab-iac` repository (checked out at `~/homelab-iac`) is the single source of truth. Key files:

- **`inventory.json`** — live IP addresses, SSH ports, and FQDNs for every node
- **`profile_infra.yaml`** — declarative state: defined roles, services, and drift detection
- **`playbooks/ai-master.yml`** — the provisioning playbook for this node

Ansible runs from `ai-master` against all other nodes via SSH. The `profile_infra.yaml` file tracks three state layers:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

Currently, `ai-master` reports **zero drift**: defined state matches detected state perfectly.

### Recent Changes (from Git log)

Recent commits show active hardening of the control plane:

- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS` — ensures the AI cannot invoke destructive tools without validation
- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) — refactored harness for safer tool execution
- **RAG sync improvements** — `sync_rag` now sends deleted document paths during incremental syncs and includes OtterWiki in Qdrant synchronization on every commit
- **Watchdog hardening** — 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction

---

## Why This Node Matters

`ai-master` is the **single pane of glass** for the entire homelab. Without it:

- No unified dashboard for monitoring nodes and models
- No Ansible orchestration — configuration drift would go undetected
- No central routing layer to dispatch inference requests intelligently

It is intentionally lightweight (no GPU, no model weights, no vector database) to keep the control plane fast, reliable, and easy to maintain.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The entire lab is defined in Git (`homelab-iac`); `ai-master` is the IaC execution engine |
| **RAG** | Retrieval-Augmented Generation | `ai-master` routes RAG queries to `orin-nano` and `agx-orin` for knowledge retrieval |
| **SSH** | Secure Shell | Ansible uses SSH to remotely configure all other nodes from `ai-master` |
| **NVMe** | Non-Volatile Memory Express | The fast SSD interface on `ai-master`'s storage; ensures quick playbook execution |
| **GPU** | Graphics Processing Unit | `ai-master` has none—deliberately excluded from inference to stay lightweight |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU compute platform; absent here, confirming no GPU workloads |
| **FQDN** | Fully Qualified Domain Name | Each node's canonical hostname used in inventory and DNS resolution |
| **YAML** | YAML Ain't Markup Language | The format for `profile_infra.yaml` and all Ansible playbooks |
| **JSON** | JavaScript Object Notation | Format of `inventory.json`—the live address registry |
| **Drift** | Configuration Drift | Difference between defined (intended) and detected (actual) state; `ai-master` has zero drift |
| **Systemd** | System Daemon | Linux init system; manages `raphael-web.service` lifecycle on this node |
| **APT** | Advanced Package Tool | Debian/Ubuntu package manager used to install control-plane dependencies |
| **MoE** | Mixture of Experts | Model architecture (e.g., Qwen4-35B-A3B) served on other nodes, not here |
| **STT/TTS** | Speech-to-Text / Text-to-Speech | Services on `orin-nano`; `ai-master` may route voice requests but hosts none locally |
| **OOM** | Out of Memory | Risk avoided by keeping heavy models off this 16 GB node |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:52 AM EST.*
