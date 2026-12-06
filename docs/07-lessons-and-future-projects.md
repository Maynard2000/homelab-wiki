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
- Docker port mappings follow the `HOST:CONTAINER` convention.
- HTTP verification was delegated to `localhost` (`ai-master`) via `delegate_to: localhost` to confirm end-to-end LAN reachability.

**Verified pattern:** Avoid port `8080` on `192.168.1.99`. Run `ss -tulpn` before assigning sandbox ports. Verify HTTP endpoints from `ai-master` using `delegate_to: localhost`.

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** Even after fixing `hosts.yml`, a leftover file at `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` containing `ansible_connection: local` overrode the inventory and caused playbooks to execute on `ai-master` (`192.168.1.102`) instead of the target node.

**Fix:** Removed the stale `host_vars` override and installed the public key `/home/maynard/.ssh/id_ed25519_homelab.pub` onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker access are now active on `192.168.1.99`.

**Verified pattern:** Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH and execute Docker/Ansible tasks cleanly. Always audit `host_vars/` directories for stale overrides that can silently redirect execution.

---

## Quick Reference Rules

These rules are distilled from the log entries and serve as guardrails for all future sandbox and appliance work:

| Rule | Detail |
|:---|:---|
| **ARM64 images only** | Every container image deployed to `sandbox-pi` must support `linux/arm64`. |
| **Alpine package manager** | Use `community.general.apk` on `appliance-pi` — never `apt` or `yum`. |
| **No systemd on appliance** | Use `ansible.builtin.service` with OpenRC on `appliance-pi`. |
| **SSH, never local** | Verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99`. |
| **Port 8080 is reserved** | A `python3` service occupies `0.0.0.0:8080` on `sandbox-pi`. Use `8088` or higher. |
| **Docker module** | Always use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist. |
| **Port mapping order** | Docker port mappings are `HOST:CONTAINER`, not `CONTAINER:HOST`. |
| **Ping before play** | Run `ansible -i ... sandbox -m ping` before any new staging playbook. |
| **Check host_vars** | Audit `host_vars/` for stale `ansible_connection: local` overrides. |

---

## Future Projects

The file `future-projects.md` in the `homelab-iac` repository currently contains only a heading:

```markdown
# Future projects
```

No projects have been documented yet. This file is a placeholder awaiting content from the homelab owner. When populated, it will track planned services, hardware upgrades, and architectural changes beyond the current sandbox/appliance pipeline.

---

## How It All Fits Together

The lessons-learned workflow is tightly coupled to the Ansible-driven deployment model used across the homelab:

1. **Prototyping** happens on `sandbox-pi` (`192.168.1.99`), where containers are built and tested with `community.docker.docker_container` via Ansible playbooks stored in `~/homelab-iac`.
2. **Inventory and connectivity** are managed through `/home/maynard/.hermes/inventories/sandbox/hosts.yml`, with SSH keys at `/home/maynard/.ssh/id_ed25519_homelab`.
3. **Deployment to production-style targets** uses `appliance-pi` (`192.168.1.167`), which runs Alpine Linux with OpenRC — a fundamentally different service management model from the `systemd`-based nodes elsewhere in the cluster.
4. **Every mistake is logged** in `LESSONS.md` with the target node, issue, root cause, fix, and a verified working pattern, ensuring the same errors are not repeated.

This Git-first, log-as-documentation approach ensures that the homelab's infrastructure knowledge persists beyond individual debugging sessions and remains accessible for future iterations.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:29 UTC.*
