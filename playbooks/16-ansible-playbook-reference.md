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

Both target nodes accept passwordless SSH using the dedicated key `/home/maynard/.ssh/id_ed25519_homelab`. The public half was pushed to `maynard@192.168.1.99` and `maynard@192.168.1.167` via `ssh-copy-id`. Passwordless `sudo` is active on both nodes, so Ansible tasks requiring root privileges execute without interactive prompts.

### Docker on `sandbox-pi`

Docker is installed and running on `sandbox-pi` (`192.168.1.99`). It is used for containerized service deployment during prototyping and staging. One important constraint: **port `8080` on `sandbox-pi` is already occupied** by a `python3` service bound to `0.0.0.0:8080`. Any container that needs to map to host port `8080` will fail with `address already in use`. Plan port allocations accordingly.

### Playbook Storage & Naming

Playbooks live under `/home/maynard/.hermes/playbooks/`. The naming convention follows a `deploy-<service>.yml` pattern (e.g., `deploy-gpt-sovits.yml`). The service bring-up SOP references a parallel path at `~/homelab-iac/playbooks/<service>.yml` for new service deployments.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure

The inventory at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` uses a clean YAML hierarchy:

```
all
 └── children
      ├── sandbox      → sandbox-pi (192.168.1.99)
      └── appliance    → appliance-pi (192.168.1.167)
```

Each host is defined with its IP address and SSH connection variables pointing to the homelab key. There are **no `host_vars` overrides** — the stale `host_vars/sandbox-pi.yml` was removed to prevent silent connection misrouting.

### Pre-Flight Connectivity Check

Before running any new playbook against a target group, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH reachability and Python availability on the remote node. A failed ping means the playbook will either hang or execute locally — both outcomes are undesirable.

### Service Bring-Up SOP

The standard workflow for deploying a new service follows four steps:

1. **Select target node** — choose the appropriate node (`sandbox-pi` for staging, `appliance-pi` for production).
2. **Prepare directory** — create the service directory on the selected node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — run the relevant playbook (e.g., `~/homelab-iac/playbooks/<service>.yml`).
4. **Start and verify** — ensure the service is running and responding.

### Port Reservation Notes

| Node (`IP`) | Reserved Port | Occupied By |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | `8080` | `python3` service on `0.0.0.0` |

When deploying Docker containers on `sandbox-pi`, avoid binding to host port `8080`. Use an alternative port or free the existing listener first.

### Key File Paths

- **Inventory:** `/home/maynard/.hermes/inventories/sandbox/hosts.yml`
- **SSH key:** `/home/maynard/.ssh/id_ed25519_homelab`
- **Playbooks:** `/home/maynard/.hermes/playbooks/`
- **Service directories:** `/opt/<service>` on target nodes

### Lessons Learned (Operational Guardrails)

- **Never use `ansible_connection: local`** in inventory or host vars unless explicitly targeting the control node. This was the root cause of playbooks silently executing on `ai-master` instead of the intended remote host.
- **Always check for port conflicts** before deploying containers, especially on `sandbox-pi` where `8080` is already in use.
- **Verify inventory structure** — play-level list syntax is fragile and error-prone. The standard `all → children` YAML hierarchy is the verified working pattern.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:07 PM EST.*
