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

**Verified pattern:** Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH and execute Docker/Ansible tasks cleanly. Always audit `host_vars/` directories for stale overrides that can shadow inventory-level settings.

---

## Quick Reference Rules

These rules are distilled from the log entries above and serve as a pre-flight checklist:

| Rule | Detail |
|:---|:---|
| ARM64 image check | Every container image deployed to `sandbox-pi` must support `linux/arm64` |
| Alpine package manager | Use `community.general.apk` on `appliance-pi` — never `apt` or `yum` |
| Alpine service control | Use `ansible.builtin.service` on `appliance-pi` — there is no `systemd` |
| Inventory connection | Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99` |
| Docker module | Use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist |
| Port hygiene | Run `ss -tulpn` on `sandbox-pi` before assigning host port mappings; port `8080` is reserved |
| Pre-flight ping | Run `ansible -i .../hosts.yml sandbox -m ping` before any new staging playbook |
| `host_vars` audit | Check for stale `host_vars/*.yml` files that override inventory connection settings |

---

## Future Projects

The file `future-projects.md` in the `homelab-iac` repository currently contains only a placeholder heading. No concrete project entries have been added yet. This section will be populated as new initiatives — such as additional sandbox services, appliance-pi hardening, or expanded IaC coverage — are scoped and prioritized.

---

## How It All Wires Together

The deployment pipeline follows a clear progression:

1. **Prototyping on `sandbox-pi`** (`192.168.1.99`): Containers are built and tested here first. Ansible playbooks target this node via SSH using the `id_ed25519_homelab` key. Docker containers are managed with `community.docker.docker_container`. Port mappings are validated against existing services before binding.

2. **Verification from `ai-master`** (`192.168.1.102`): HTTP endpoint checks are delegated back to `ai-master` using `delegate_to: localhost`, confirming that services deployed on `sandbox-pi` are reachable across the LAN.

3. **Production deployment to `appliance-pi`** (`192.168.1.167`): Once a container or service is validated in the sandbox, it moves to `appliance-pi`, which runs a minimal Alpine Linux environment. Package installation uses `apk`, and service management uses OpenRC via `ansible.builtin.service`.

4. **Inventory and variable management**: All Ansible inventories live under `/home/maynard/.hermes/inventories/sandbox/`. The `hosts.yml` file defines the `all → children → sandbox / appliance` hierarchy. Any `host_vars/` files must be audited to prevent connection overrides.

This sandbox-first, verify-then-deploy workflow ensures that every change is tested on ARM64 hardware before reaching the production-style appliance node, reducing deployment risk across the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:41 UTC.*
