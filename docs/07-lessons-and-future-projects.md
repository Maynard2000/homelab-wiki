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
- Delegated the `ansible.builtin.uri` HTTP check to `localhost` (`ai-master`) to verify end-to-end LAN reachability after deployment.

**Verified pattern:** Avoid port `8080` on `192.168.1.99`. Run `ss -tulpn` before assigning sandbox ports. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** Even after fixing `hosts.yml`, a leftover file at `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` containing `ansible_connection: local` silently overrode the inventory and caused playbooks to execute on `ai-master` (`192.168.1.102`) instead of `sandbox-pi`.

**Fix:** Removed the stale `host_vars` override and installed the public key `/home/maynard/.ssh/id_ed25519_homelab.pub` onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker access are now active on `sandbox-pi`.

**Verified pattern:** Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH and execute Docker/Ansible tasks cleanly.

---

## Quick Reference Rules

These rules are distilled from the log entries and serve as guardrails for all future sandbox and appliance work:

| Rule | Detail |
|:---|:---|
| **ARM64 check** | Always verify container images support `linux/arm64` before deploying to `sandbox-pi`. |
| **Alpine package manager** | Use `community.general.apk` (not `apt` or `yum`) on `appliance-pi`. |
| **No systemd on Alpine** | Use `ansible.builtin.service` with OpenRC on `appliance-pi`. |
| **Inventory connection** | Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99`. |
| **Port 8080 reserved** | Port `8080` on `sandbox-pi` is occupied by a `python3` service. Use `8088` or another free port. |
| **Docker module** | Use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist. |
| **Port mapping syntax** | Docker port mappings follow `HOST:CONTAINER` order. |
| **Pre-flight ping** | Run `ansible -i ... sandbox -m ping` before any new playbook execution. |
| **Port audit** | Run `ss -tulpn` on `sandbox-pi` before assigning new host ports. |
| **HTTP verification** | Delegate `ansible.builtin.uri` checks to `localhost` (`ai-master`) for LAN reachability testing. |
| **host_vars precedence** | Check for stale `host_vars/*.yml` files that can silently override inventory connection settings. |

---

## Future Projects

The file `homelab-iac/docs/future-projects.md` currently contains only a heading (`# Future projects`) with no content. It remains a placeholder awaiting entries. No planned projects, milestones, or roadmap items have been recorded at this time.

---

## Summary

All three logged lessons stem from the same root theme: **Ansible's configuration precedence and environment assumptions can silently redirect execution to the wrong host or fail on missing modules.** The fixes — restructuring the inventory YAML, removing stale `host_vars`, auditing ports, and using the correct `community.docker` collection — are now codified as quick-reference rules. The sandbox-to-appliance pipeline (`sandbox-pi` → `appliance-pi`) is operational over passwordless SSH, and both nodes are ready for containerized service deployment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:34 AM EST.*
