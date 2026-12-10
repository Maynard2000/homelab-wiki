# Ansible Playbook Reference – Full Catalog with Variables and Usage

> **Author:** Raphael (`ai-master`) · **Scope:** Homelab IaC playbooks, inventory structure, and deployment patterns across `sandbox-pi` and `appliance-pi`.

---

## 1. What Is Installed & Configured

The homelab's Infrastructure-as-Code layer is built around **Ansible**, managed from the control node `ai-master` (`192.168.1.102`). Two target nodes are provisioned:

| Node (`IP`) | OS / Init | Role |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi (Linux) | Container prototyping & staging |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux (OpenRC, busybox) | Production appliance |

Key components in place:

- **Ansible inventory** at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` — standard YAML hierarchy (`all → children → sandbox / appliance`).
- **SSH key** `/home/maynard/.ssh/id_ed25519_homelab` — deployed to both targets via `ssh-copy-id`, enabling passwordless SSH and passwordless `sudo`.
- **Docker** — active on `sandbox-pi`; used for containerized service deployment.
- **Playbooks** — stored under `/home/maynard/.hermes/playbooks/` (e.g., `deploy-gpt-sovits.yml`).

---

## 2. What Each Service / Component Does

### Inventory System

The inventory file is the single source of truth for which hosts Ansible targets. It uses a proper YAML group structure rather than play-level list syntax. This prevents the critical misconfiguration where `ansible_connection: local` caused playbooks to execute on `ai-master` itself instead of SSH-ing to the intended remote node. A stale `host_vars/sandbox-pi.yml` override with `ansible_connection: local` was also discovered and removed — it silently overrode the corrected `hosts.yml` and ran playbooks on the wrong machine.

### SSH Connectivity

Both target nodes connect over passwordless SSH using the dedicated key `/home/maynard/.ssh/id_ed25519_homelab`. The public key was installed onto `maynard@192.168.1.99` and `maynard@192.168.1.167` via `ssh-copy-id`. Passwordless `sudo` is active on both nodes, allowing Ansible to execute privileged tasks without interactive prompts.

### Docker on `sandbox-pi`

Docker is active on `sandbox-pi` (`192.168.1.99`) and serves as the container runtime for prototyping services. A known constraint: **port `8080` is already occupied** by a `python3` service listening on `0.0.0.0:8080`. Any container bind targeting host port `8080` will fail with `address already in use`. Plan container port mappings accordingly.

### Playbook Directory

Playbooks live under `/home/maynard/.hermes/playbooks/`. Each playbook targets a specific service or node group. The standard deployment path for new services follows the runbook SOP: create a service directory on the target node (e.g., `/opt/<service>`), then deploy via an Ansible playbook (e.g., `~/homelab-iac/playbooks/<service>.yml`).

---

## 3. How It Is Deployed & Wired Together

### Pre-Flight Verification

Before running any new staging playbook, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH reachability and that the inventory resolves to the correct remote host — not `ai-master` itself.

### Service Bring-Up SOP

The standard workflow for deploying a new service across the homelab:

1. **Select target node** — choose the appropriate node (`sandbox-pi` for staging, `appliance-pi` for production).
2. **Prepare directory** — create the service directory on the selected node (e.g., `/opt/<service>`).
3. **Deploy service** — use Ansible playbooks to deploy (e.g., `~/homelab-iac/playbooks/<service>.yml`).
4. **Start service** — ensure the service is running and healthy.

### Inventory Structure (Correct Pattern)

The inventory at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` uses this hierarchy:

```
all
 └── children
      ├── sandbox    → sandbox-pi (192.168.1.99)
      └── appliance  → appliance-pi (192.168.1.167)
```

Each host connects via SSH using `/home/maynard/.ssh/id_ed25519_homelab`. No `ansible_connection: local` overrides exist — they were identified as a critical misconfiguration source and removed.

### Known Pitfalls & Lessons

- **Stale `host_vars` overrides** — A leftover `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently overrode the corrected `hosts.yml`, causing playbooks to run on `ai-master` instead of the intended target. Always audit `host_vars/` directories after inventory changes.
- **Port conflicts on `sandbox-pi`** — Host port `8080` is occupied by a `python3` service. Container port bindings to `8080` will fail. Use an alternative port or stop the conflicting service first.
- **Play-level list syntax** — Using inline host lists in plays (instead of inventory groups) bypasses group variables and connection settings. Always reference inventory groups.

### Data Flow Summary

```
ai-master (192.168.1.102)
  │
  ├── SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │                                   └── Docker containers
  │
  └── SSH (id_ed25519_homelab) ──► appliance-pi (192.168.1.167)
                                      └── Production services
```

All Ansible tasks originate from `ai-master`, authenticate via the dedicated SSH key, and execute remotely on the target nodes. No local execution fallback exists — every playbook run is a true remote deployment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:07 PM EST.*
