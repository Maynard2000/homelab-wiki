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

**Verified pattern:** Avoid port `8080` on `192.168.1.99`. Run `ss -tulpn` before assigning sandbox ports. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** Even after fixing `hosts.yml`, a leftover file at `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` containing `ansible_connection: local` silently overrode the inventory and caused playbooks to execute on `ai-master` (`192.168.1.102`) instead of the intended target.

**Fix:** Removed the stale `host_vars` override and installed the public key `/home/maynard/.ssh/id_ed25519_homelab.pub` onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker access are now active on `sandbox-pi`.

**Verified pattern:** Both `sandbox-pi` and `appliance-pi` connect over passwordless SSH and execute Docker/Ansible tasks cleanly. Always audit `host_vars/` directories for stale overrides before running playbooks.

---

## Quick Reference Rules

These rules are distilled from the log entries and serve as a pre-flight checklist:

| Rule | Detail |
|:---|:---|
| **ARM64 images only** | Every container deployed to `sandbox-pi` must have a `linux/arm64` manifest. |
| **Alpine package manager** | Use `community.general.apk` on `appliance-pi`; never assume `apt` or `yum`. |
| **No systemd on appliance** | `appliance-pi` uses OpenRC. Use `ansible.builtin.service` for service control. |
| **SSH, never local** | Verify `ansible_connection` is set to `ssh` (not `local`) before any remote playbook run. |
| **Ping before play** | Run `ansible -i <inventory> <group> -m ping` as a gate check. |
| **Port 8080 is taken** | `sandbox-pi` has a `python3` service on `0.0.0.0:8080`. Use `8088` or higher for staging. |
| **Docker module** | Use `community.docker.docker_container`, not `ansible.builtin.docker_container`. |
| **Port mapping syntax** | Docker port mappings follow `HOST:CONTAINER` order. |
| **Audit host_vars** | Stale `host_vars/*.yml` files override inventory settings silently. |

---

## Future Projects

The file `homelab-iac/docs/future-projects.md` currently exists as a placeholder with no content. It is reserved for documenting planned expansions to the homelab infrastructure — new nodes, services, or architectural changes that have been scoped but not yet implemented.

---

## How the Pieces Wire Together

The deployment pipeline follows a clear flow:

1. **Authoring:** Playbooks and inventory files live in `~/homelab-iac` on `ai-master` and are committed to Git before execution.
2. **Inventory resolution:** Ansible reads `/home/maynard/.hermes/inventories/sandbox/hosts.yml` to resolve target hosts (`sandbox-pi`, `appliance-pi`) and their SSH connection parameters.
3. **SSH transport:** All remote tasks authenticate via `/home/maynard/.ssh/id_ed25519_homelab` over passwordless SSH.
4. **Staging on sandbox-pi:** Containers are prototyped and tested on `sandbox-pi` (`192.168.1.99`) using `community.docker.docker_container` with ARM64-compatible images.
5. **Verification:** HTTP endpoint checks are delegated back to `ai-master` via `delegate_to: localhost` to confirm LAN reachability.
6. **Production deployment:** Validated configurations are deployed to `appliance-pi` (`192.168.1.167`), which runs Alpine Linux with OpenRC service management.

This staging-to-production pattern ensures that every container image and Ansible task is proven on ARM64 hardware before reaching the appliance node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:49 AM EST.*
