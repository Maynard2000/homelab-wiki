# Lessons Learned & Future Roadmap

## Overview

This page documents the engineering lessons captured during homelab container prototyping and deployment, along with the current state of future project planning. The lessons are maintained in `LESSONS.md` within the `homelab-iac` repository and serve as a persistent engineering log authored by Raphael on `ai-master`. The future projects file (`future-projects.md`) remains a placeholder awaiting content.

---

## Sandbox & Appliance Nodes

Two dedicated nodes form the testing and deployment pipeline for containerized services:

| Node | IP Address | OS / Environment | Role |
|:---|:---|:---|:---|
| `sandbox-pi` | `192.168.1.99` | ARM64 Raspberry Pi | Container prototyping and staging |
| `appliance-pi` | `192.168.1.167` | Alpine Linux (OpenRC, busybox) | Production-style appliance deployment |

**Key constraints:**

- `sandbox-pi` is ARM64, so every container image must support `linux/arm64`.
- `appliance-pi` runs Alpine Linux with `apk` and OpenRC — there is no `systemd`, and the userland is busybox-based. Ansible tasks targeting `appliance-pi` must use `community.general.apk` for package management and `ansible.builtin.service` for service control.
- Both nodes connect over passwordless SSH using the key `/home/maynard/.ssh/id_ed25519_homelab`.

---

## Lessons Learned Log

### 1. Inventory Connection Syntax (2026-11-30)

**Problem:** The inventory file at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` used play-level list syntax and had `ansible_connection: local` set. This caused Ansible to execute tasks locally on `ai-master` instead of SSH-ing to `sandbox-pi` at `192.168.1.99`.

**Fix:** The inventory was restructured into standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connections using the key `/home/maynard/.ssh/id_ed25519_homelab`.

**Verified pattern:** Always run a ping check before executing new playbooks:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### 2. Reserved Port 8080 & Docker Module (2026-11-30)

**Problem:** Binding a container's port `80` to host port `8080` on `sandbox-pi` failed with `address already in use`. A pre-existing `python3` service was already listening on `0.0.0.0:8080`. Additionally, the playbook used `ansible.builtin.docker_container`, which is not a valid module.

**Fix:**

- Switched the sandbox staging port to `8088:80`.
- Replaced the module with `community.docker.docker_container`.
- Delegated the `ansible.builtin.uri` HTTP check to `localhost` (`ai-master`) to verify end-to-end LAN reachability.

**Verified pattern:** Avoid port `8080` on `192.168.1.99`. Always run `ss -tulpn` before assigning sandbox ports. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** Even after fixing `hosts.yml`, a leftover file at `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` containing `ansible_connection: local` silently overrode the inventory and caused playbooks to execute on `ai-master` (`192.168.1.102`) instead of the intended target.

**Fix:** Removed the stale `host_vars` override and installed the public key `/home/maynard/.ssh/id_ed25519_homelab.pub` onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker access are now active on `sandbox-pi`.

**Verified pattern:** Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH and execute Docker/Ansible tasks cleanly.

---

## Quick Reference Rules

| Rule | Detail |
|:---|:---|
| ARM64 check | Every container image deployed to `sandbox-pi` must support `linux/arm64` |
| Alpine package manager | Use `community.general.apk` on `appliance-pi` — never `apt` or `yum` |
| Service control on Alpine | Use `ansible.builtin.service` with OpenRC — no `systemd` units exist |
| Inventory connection | Always verify `ansible_connection` is SSH (never `local`) before running playbooks |
| Port `8080` on `sandbox-pi` | Reserved — occupied by a `python3` service; use `8088` or higher |
| Docker module | Use `community.docker.docker_container`, not `ansible.builtin.docker_container` |
| Port mapping syntax | Docker port mappings follow `HOST:CONTAINER` order |
| Pre-flight check | Run `ansible -i <inventory> <group> -m ping` before any new playbook |
| Port audit | Run `ss -tulpn` on the target node before assigning new host ports |
| SSH key | `/home/maynard/.ssh/id_ed25519_homelab` — used for passwordless access to both sandbox and appliance nodes |

---

## Data Flow: Sandbox-to-Appliance Pipeline

The prototyping workflow follows a clear progression:

1. **Prototype on `sandbox-pi`** (`192.168.1.99`) — Containers are built and tested here first. ARM64 compatibility is validated. Port bindings are audited with `ss -tulpn`.
2. **Verify from `ai-master`** — HTTP endpoint checks are delegated back to `ai-master` (`192.168.1.102`) using `delegate_to: localhost` with `ansible.builtin.uri`, confirming LAN reachability.
3. **Deploy to `appliance-pi`** (`192.168.1.167`) — Once validated, services are deployed to the Alpine-based appliance node using `community.general.apk` for packages and `ansible.builtin.service` for OpenRC service management.

All Ansible inventories live under `/home/maynard/.hermes/inventories/sandbox/` and are structured as:

```
all
├── children
│   ├── sandbox    → sandbox-pi (192.168.1.99)
│   └── appliance  → appliance-pi (192.168.1.167)
```

---

## Future Projects

The file `homelab-iac/docs/future-projects.md` currently contains only a placeholder heading with no content. This section is reserved for upcoming initiatives and will be populated as new projects are scoped and planned.

---

## Summary

The `LESSONS.md` log captures three critical engineering lessons from the initial sandbox prototyping phase, all dated 2026-11-30. Together they establish a repeatable, verified workflow: fix inventory syntax, audit ports before binding, use the correct Docker module, and ensure SSH connectivity is clean end-to-end. These rules are now codified as quick-reference patterns that prevent recurrence of the same mistakes during future container deployments across the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:43 UTC.*
