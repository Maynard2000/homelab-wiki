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

Both target nodes accept passwordless SSH using the dedicated key `/home/maynard/.ssh/id_ed25519_homelab`. The public half was pushed to `maynard@192.168.1.99` and `maynard@192.168.1.167` via `ssh-copy-id`. Passwordless `sudo` is configured on both nodes, so Ansible tasks requiring root (Docker operations, package installs, service management) execute without interactive prompts.

### Docker on `sandbox-pi`

Docker is active on `sandbox-pi` (`192.168.1.99`) and serves as the container runtime for prototyping services. A known constraint: **port `8080` is already occupied** on `sandbox-pi` by an existing `python3` service listening on `0.0.0.0:8080`. Any container bind targeting host port `8080` will fail with `address already in use`. Plan container port mappings accordingly.

### Playbook Directory

Playbooks live under `/home/maynard/.hermes/playbooks/`. The service bring-up SOP references a parallel path at `~/homelab-iac/playbooks/<service>.yml` for new service deployments. Both paths are used depending on whether the playbook is a one-off staging script or a formalized service module.

---

## 3. How It Is Deployed & Wired Together

### Service Bring-Up SOP

The standard procedure for deploying a new service follows four steps:

1. **Select target node** — choose from the available pool (`orin`, `appliance`, `pi4-worker-01`, etc.).
2. **Prepare directory** — create the service directory on the selected node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — run the relevant playbook (e.g., `~/homelab-iac/playbooks/<service>.yml`).
4. **Start and verify** — ensure the service is running and healthy.

### Pre-Flight Connectivity Check

Before running any new staging playbook, always verify SSH reachability:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms the inventory resolves correctly and the target node responds over SSH — catching `ansible_connection: local` regressions before they cause silent misfires.

### Inventory Structure (Correct Pattern)

The `hosts.yml` file uses a standard YAML hierarchy:

```yaml
all:
  children:
    sandbox:
      hosts:
        sandbox-pi:
          ansible_host: 192.168.1.99
    appliance:
      hosts:
        appliance-pi:
          ansible_host: 192.168.1.167
```

- **No `ansible_connection: local`** at play or host level.
- **No stale `host_vars/` overrides** — the directory `/home/maynard/.hermes/inventories/sandbox/host_vars/` should remain empty or absent.
- SSH identity is set globally via `ansible_ssh_private_key_file` pointing to `/home/maynard/.ssh/id_ed25519_homelab`.

### Lessons Learned & Pitfalls

| Pitfall | Impact | Fix |
|---|---|---|
| Play-level list syntax in inventory | Ansible ignores group targeting | Use `all → children` YAML structure |
| Stale `host_vars/sandbox-pi.yml` | Overrides `hosts.yml`, runs locally | Delete the file; verify with `ping` |
| Port `8080` conflict on `sandbox-pi` | Container bind fails | Choose an alternate host port |

### Data Flow Summary

```
ai-master (192.168.1.102)
  │
  ├─ SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │                                 └─ Docker runtime
  │                                 └─ /opt/<service> directories
  │
  └─ SSH (id_ed25519_homelab) ──► appliance-pi (192.168.1.167)
                                    └─ Alpine / OpenRC services
                                    └─ /opt/<service> directories
```

All Ansible execution originates from `ai-master`, fans out over SSH to the two managed nodes, and deploys containers or native services depending on the target's OS and role.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:13 PM EST.*
