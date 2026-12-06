# Operational Runbooks & Future Roadmap

This page consolidates the homelab's standard operating procedures into a single reference: **service bringup**, **OtterWiki migration**, and the **Scout & Surgeon AST code-editing workflow**, followed by the current state of the roadmap.

Everything below is transcribed from `~/homelab-iac/docs`. Where a source document is silent, this page says so rather than filling the gap.

## Source Map

| Source document | Content contributed |
|---|---|
| `docs/runbooks/service-bringup-sop.md` | Pre-flight checklist, 5-step bringup procedure, verification/rollback, post-deployment hygiene |
| `docs/runbooks/migrate-otterwiki.md` | 4-step OtterWiki container migration (compose down → rsync → playbook update → verify/cleanup) |
| `docs/runbooks/scout-and-surgeon-ast-code-editing-workflow.md` | 5-stage map/scout/surgeon/verify/approve pipeline for multi-file code edits |
| `docs/LESSONS.md` | Hard-won constraints on `sandbox-pi` and `appliance-pi` that gate any bringup |
| `docs/future-projects.md` | Roadmap file — currently contains only the heading `# Future projects` |

---

## Part 1 — Service Bringup SOP

### Purpose & Scope

The SOP governs bringing up a **new service on the homelab cluster**. It applies to all nodes and services that require manual setup.

### Pre-Flight Checklist

| Check | What it means in practice |
|---|---|
| **Node Selection** | Choose a node based on the service requirements (e.g., CPU, RAM, GPU). |
| **Memory/VRAM Budget** | Ensure the node has sufficient resources. |
| **Port Availability** | Verify that the required ports are not in use. |
| **Secrets Handling** | Securely manage any secrets or credentials. |

### Node Inventory (as named in the SOP)

The SOP enumerates these inventory targets for step 1:

`pihole` · `maynard-ThinkPad-P53` · `sandbox` · `ai-master` · `maynard-Z170N-Gaming-5` · `agx-orin` · `appliance` · `pi4-worker-01`

IP addresses are **not** listed in the SOP itself. The IPs that appear elsewhere in `docs/` are:

| Node label | IP | Where that IP is documented |
|---|---|---|
| `sandbox` (`sandbox-pi`) | `192.168.1.99` | `docs/LESSONS.md` |
| `appliance` (`appliance-pi`) | `192.168.1.167` | `docs/LESSONS.md` |
| `ai-master` | `192.168.1.102` | `docs/LESSONS.md` |
| `maynard-Z170N-Gaming-5` (`z170n`) | `192.168.1.103` | Scout & Surgeon runbook |
| `orin-nano` | `192.168.1.116` | Scout & Surgeon runbook |
| `agx-orin` | `192.168.1.128` | Scout & Surgeon runbook |

> **Note:** `orin-nano` appears in the Scout & Surgeon runbook but is **not** in the SOP's node list. Conversely, `pihole`, `maynard-ThinkPad-P53`, and `pi4-worker-01` are in the SOP list but have no IP recorded in these docs.

### Step-by-Step Procedure

1. **Select Node** — Based on the service requirements, select a node from the inventory.
2. **Prepare Directory** — Create the service directory on the selected node (e.g., `/opt/<service>`).
3. **Deploy Service** — Use Ansible playbooks to deploy the service (e.g., `~/homelab-iac/playbooks/<service>.yml`).
4. **Start Service** — Ensure the service is started and enabled using the appropriate init system (**systemd** or **OpenRC**).
5. **Verify Service** — Check the service status and logs to ensure it is running correctly.

```
   ┌───────────────────────────────────────────────────────────────┐
   │ PRE-FLIGHT: node fit │ RAM/VRAM │ free ports │ secrets        │
   └───────────────────────────────┬───────────────────────────────┘
                                   │ pass
                                   ▼
   ┌───────────────────────────────────────────────────────────────┐
   │ 1. Select Node   (inventory: pihole … pi4-worker-01)          │
   │ 2. Prepare Dir   (/opt/<service>)                             │
   │ 3. Deploy        (~/homelab-iac/playbooks/<service>.yml)      │
   │ 4. Start+Enable  (systemd  OR  OpenRC)                        │
   │ 5. Verify        (status + logs)                              │
   └───────────────────────────────┬───────────────────────────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    │ healthy                     │ unhealthy
                    ▼                             ▼
        ┌───────────────────────┐     ┌───────────────────────┐
        │ POST-DEPLOY HYGIENE   │     │ ROLLBACK + troubleshoot│
        │ git commit            │     └───────────────────────┘
        │ wiki: home.md +       │
        │       services/       │

---
*Auto-curated by Raphael (`agx-orin`) from Git on 2026-12-06 07:32 UTC.*
