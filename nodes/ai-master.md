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

- **ansible** — the orchestration engine itself, used to push configuration to all other nodes
- **git** — version control client for the `~/homelab-iac` repository
- **python3** — runtime dependency for Ansible modules and Raphael tooling

### Phase 2 — Raphael Web Service

- The `raphael-web.service` systemd unit is installed and enabled
- Serves the Raphael dashboard on port `8090`
- Runs as a user-space process (not a system daemon), keeping the attack surface minimal

---

## How It Wires Together

### Ansible Orchestration Flow

`ai-master` holds the canonical IaC repository at `~/homelab-iac`. This repo contains:

- `inventory.json` — live addresses and specs for every node
- `profile_infra.yaml` — declarative intent (roles, services, drift tracking)
- `playbooks/` — per-node provisioning playbooks

When a configuration change is needed, the operator commits to the repo, and Ansible executes against the target nodes using SSH. The `ai-master` node is the **single source of truth** for lab state.

### Raphael Control Plane

The Raphael web interface on port `8090` provides:

- **PI routing** — directs user prompts to the appropriate inference tier
- **Tool registries** — exposes available tools to the LLM harness
- **State management** — tracks conversation context and task state

It never handles heavy model weights or vector databases—those live on `orin-nano` (Qdrant + RAG) and the GPU nodes (`maynard-Z170N-Gaming-5`, `agx-orin`).

### Data Flow Summary

1. User interacts with Raphael UI (`ai-master:8090`)
2. Raphael routes tasks to Tier-1 (`maynard`) or Tier-2 (`agx-orin`) inference
3. RAG context is fetched from `orin-nano` (Qdrant on port `6333`)
4. Results stream back through Raphael to the user
5. Configuration changes are codified in `~/homelab-iac` and pushed via Ansible

### Drift Detection

The `profile_infra.yaml` file tracks three states per node:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

For `ai-master`, all three states are `active` with **zero drift**—the node matches its declared intent exactly.

---

## Recent Changes (from Git)

Recent commits show active development on the harness and RAG pipeline:

- **4-phase state machine** extracted (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`)
- **2-stage stall abort** and ticket dedup for watchdog hardening
- **Incremental RAG sync** now sends deleted document paths
- **OtterWiki** included in `sync_rag` and Qdrant sync on every commit
- **Secret redaction** added to ticket handling

These changes affect the control plane's tooling but do not alter `ai-master`'s service footprint.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The entire lab is defined in `~/homelab-iac`; `ai-master` is the repo host |
| **RAG** | Retrieval-Augmented Generation | Raphael fetches context from Qdrant on `orin-nano` before inference |
| **PI** | Prompt Interface (or Personal Intelligence) | The routing layer that directs user prompts to the right model tier |
| **NVMe** | Non-Volatile Memory Express | Fast SSD protocol; `ai-master` uses a 238.5 GB NVMe drive |
| **SSH** | Secure Shell | Ansible uses SSH to push config to all remote nodes |
| **IaC repo** | Infrastructure as Code repository | `~/homelab-iac` — the single source of truth for lab state |
| **Drift** | Configuration Drift | When detected state diverges from defined intent; `ai-master` has zero drift |
| **Systemd** | System and Service Manager | Linux init system; manages `raphael-web.service` lifecycle |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU compute platform; absent on `ai-master` (no discrete GPU) |
| **Qdrant** | (vector DB name) | Vector similarity database on `orin-nano` and `agx-orin`; `ai-master` does not host it |
| **KV-cache** | Key-Value Cache | Inference optimization; irrelevant here since `ai-master` runs no models |
| **MoE** | Mixture of Experts | Model architecture (e.g., Qwen4-35B-A3B on `agx-orin`); not run on this node |
| **STT/TTS** | Speech-to-Text / Text-to-Speech | Services on `orin-nano`; `ai-master` is purely text/UI |
| **OOM** | Out of Memory | Risk when loading large models; avoided by keeping `ai-master` model-free |
| **TTL** | Time to Live | Cache/record expiry; relevant to RAG sync freshness |
| **FQDN** | Fully Qualified Domain Name | Network addressing; resolved from `inventory.json` |
| **NUMA** | Non-Uniform Memory Access | Memory architecture; `ai-master` has a single NUMA node (node0) |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:57 PM EST.*
