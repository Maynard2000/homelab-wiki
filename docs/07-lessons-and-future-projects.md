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

**Problem:** Even after fixing `hosts.yml`, a leftover file at `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` containing `ansible_connection: local` overrode the inventory and caused playbooks to execute on `ai-master` (`192.168.1.102`) instead of the intended target.

**Fix:** Removed the stale `host_vars` override and installed the public key `/home/maynard/.ssh/id_ed25519_homelab.pub` onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker access are now active on `sandbox-pi`.

**Verified pattern:** Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH and execute Docker/Ansible tasks cleanly.

---

## Quick Reference Rules

These rules are distilled from the log entries and serve as a pre-flight checklist:

| Rule | Detail |
|:---|:---|
| **ARM64 check** | Always verify container images support `linux/arm64` before deploying to `sandbox-pi`. |
| **Alpine compatibility** | On `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for service control — no `systemd`. |
| **SSH connection** | Inventory `ansible_connection` must be `ssh`, never `local`, when targeting `192.168.1.99`. |
| **Port hygiene** | Port `8080` is reserved on `sandbox-pi`. Run `ss -tulpn` before assigning new ports. |
| **Docker module** | Use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist. |
| **Port mapping syntax** | Docker port mappings follow `HOST:CONTAINER` order. |
| **Ping before play** | Run `ansible -i ... sandbox -m ping` before any new playbook execution. |
| **host_vars audit** | Check for stale `host_vars` files that can silently override inventory connection settings. |

---

## Future Projects

The file `homelab-iac/docs/future-projects.md` currently contains only a placeholder heading with no content. This section will be populated as new initiatives are scoped and prioritized.

---

## How the Pieces Wire Together

The deployment pipeline follows a clear flow:

1. **Authoring:** Playbooks and inventory files live in `~/homelab-iac` on `ai-master` (`192.168.1.102`). All changes are committed to Git before execution.
2. **Inventory:** The inventory at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` defines two child groups — `sandbox` (`sandbox-pi`) and `appliance` (`appliance-pi`) — both connected via SSH with the key `/home/maynard/.ssh/id_ed25519_homelab`.
3. **Staging on `sandbox-pi`:** Container images are prototyped and tested on the ARM64 Raspberry Pi. Services are bound to non-conflicting host ports (e.g., `8088:80`). HTTP reachability is verified from `ai-master` using `delegate_to: localhost`.
4. **Deployment to `appliance-pi`:** Once validated, services are deployed to the Alpine Linux appliance node using `apk` for package management and OpenRC for service control.
5. **Lessons capture:** Every mistake, root cause, and verified fix is logged in `LESSONS.md` to prevent regression and accelerate future deployments.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:48 UTC.*
