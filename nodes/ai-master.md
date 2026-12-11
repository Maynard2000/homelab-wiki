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
- **git** — version-control client for pulling/pushing the `homelab-iac` repository
- **python3** — runtime dependency for Ansible modules and Raphael tooling

### Phase 2 — Service Configuration

- `raphael-web.service` is installed as a systemd unit and enabled at boot
- The `~/homelab-iac` repository is cloned and kept current on this node

---

## How It Wires Together

### Data Flow

```
User Browser ──:8090──▶ raphael-web (ai-master)
                              │
                              ▼
                     Ansible Playbooks ──SSH──▶ All Other Nodes
```

1. **Inbound:** Users hit `ai-master:8090` to reach the Raphael dashboard.
2. **Outbound (orchestration):** Ansible SSHes into every registered node (`orin-nano`, `maynard-Z170N-Gaming-5`, `agx-orin`, `pihole`) to apply configuration.
3. **Outbound (RAG sync):** Recent commits show `sync_rag` and Qdrant sync operations—`ai-master` pushes document updates (including OtterWiki paths) to the vector database on `orin-nano` and `agx-orin`.

### Key Integration Points

- **Inventory source:** `~/homelab-iac/inventory.json` — the single source of truth for node addresses, SSH ports, and FQDNs
- **Profile definition:** `profile_infra.yaml` — declares roles, services, and expected state for every node; `ai-master` itself is defined here with `drift: none`
- **State semantics:** The profile uses a three-tier model:
  - **Defined** — operator-authored intent (authoritative)
  - **Detected** — machine-observed reality (read-only, refreshed by discovery)
  - **Future** — planned work (excluded from drift calculations)

### Recent Operational Changes

Recent commits reveal active development on the control plane:

- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) — the harness now uses a structured execution pipeline for tool invocations
- **2-stage stall abort** in the watchdog — prevents hung operations from blocking the control plane
- **Ticket dedup and max-seq IDs** — operational ticketing system hardened against duplicates
- **Secret redaction** — sensitive values are scrubbed from logs and outputs
- **Incremental RAG sync** — deleted document paths are now sent during `sync_rag`, keeping vector stores consistent with the wiki

---

## What ai-master Does NOT Do

| Excluded | Reason |
|----------|--------|
| LLM inference | No GPU; models run on `maynard` and `agx-orin` |
| Vector DB hosting | Qdrant runs on `orin-nano` and `agx-orin` |
| STT/TTS | Speech services run on `orin-nano` |
| DNS/DHCP | Handled by `pihole` |

This separation keeps the control plane lightweight and ensures that heavy workloads never compete with orchestration tasks for resources.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **NVMe** | Non-Volatile Memory Express | `ai-master`'s SSD uses NVMe for fast I/O during Ansible runs and git operations |
| **SSH** | Secure Shell | The protocol Ansible uses to remotely configure every other node from `ai-master` |
| **RAG** | Retrieval-Augmented Generation | `ai-master` syncs wiki documents to vector stores so inference nodes can retrieve context |
| **IaC** | Infrastructure as Code | The entire lab—including `ai-master` itself—is defined declaratively in YAML and managed via Ansible |
| **FQDN** | Fully Qualified Domain Name | Each node's address is resolved via FQDN in `inventory.json` for reliable cross-node communication |
| **Drift** | Configuration Drift | The difference between *defined* (intended) state and *detected* (actual) state; `ai-master` reports `drift: none` |
| **Systemd** | System and Service Manager | Linux init system that manages `raphael-web.service` lifecycle (start, enable, restart) |
| **GPU** | Graphics Processing Unit | `ai-master` has none—this is why it's excluded from inference and dedicated to control tasks |
| **DHCP** | Dynamic Host Configuration Protocol | Network address assignment; handled by `pihole`, not `ai-master` |
| **STT/TTS** | Speech-to-Text / Text-to-Speech | Audio services running on `orin-nano`; `ai-master` does not host these |
| **YAML** | YAML Ain't Markup Language | The format used for `profile_infra.yaml` and node inventory definitions |
| **MT/s** | Mega Transfers per Second | RAM speed metric; `ai-master`'s DDR4 runs at 2666 MT/s |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:27 PM EST.*
