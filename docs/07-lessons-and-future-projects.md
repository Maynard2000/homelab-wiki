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
- Delegated the `ansible.builtin.uri` HTTP check to `localhost` (`ai-master`) to verify end-to-end LAN reachability after container deployment.

**Verified pattern:** Avoid port `8080` on `192.168.1.99`. Always check `ss -tulpn` before assigning sandbox ports. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** Even after fixing `hosts.yml`, a leftover file at `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` containing `ansible_connection: local` silently overrode the inventory and caused playbooks to execute on `ai-master` (`192.168.1.102`) instead of the intended target.

**Fix:** Removed the stale `host_vars` override and installed the public key `/home/maynard/.ssh/id_ed25519_homelab.pub` onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker access are now active on `sandbox-pi`.

**Verified pattern:** Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH and execute Docker/Ansible tasks cleanly.

---

## Quick Reference Rules

These are the distilled rules extracted from the lessons log, maintained at the top of `LESSONS.md`:

| Rule | Detail |
|:---|:---|
| ARM64 check | `sandbox-pi` is ARM64 — always verify container images support `linux/arm64` |
| Alpine userland | `appliance-pi` uses `apk` + OpenRC (no `systemd`, busybox) — use `community.general.apk` and `ansible.builtin.service` |
| SSH connection | Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99` |
| Port 8080 | Reserved on `sandbox-pi` by a `python3` service — use `8088` or another free port |
| Docker module | Use `community.docker.docker_container`, not `ansible.builtin.docker_container` |
| Port mapping syntax | Docker port mappings must be `HOST:CONTAINER` |
| Pre-flight ping | Run `ansible -i .../hosts.yml sandbox -m ping` before any new playbook |
| Port audit | Run `ss -tulpn` on the target before assigning ports |
| HTTP verification | Delegate `uri` checks to `localhost` (`ai-master`) for LAN reachability |

---

## Future Projects

The file `future-projects.md` in the `homelab-iac` repository currently contains only a placeholder heading:

```markdown
# Future projects
```

No concrete project entries have been added yet. This file is reserved for documenting upcoming infrastructure initiatives, new service deployments, or architectural expansions as they are planned.

---

## How the Pieces Wire Together

The deployment pipeline follows a clear flow from control plane to edge:

1. **Authoring:** Playbooks and inventory files live in `~/homelab-iac` on `ai-master` (the control plane). All changes are committed to Git before execution.
2. **Inventory:** The inventory at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` defines two child groups — `sandbox` and `appliance` — each pointing to their respective Pi nodes via SSH with the `id_ed25519_homelab` key.
3. **Staging on `sandbox-pi`:** Containers are first prototyped on `sandbox-pi` (`192.168.1.99`). ARM64 compatibility is verified, ports are audited with `ss -tulpn`, and HTTP endpoints are checked from `ai-master` using delegated `uri` tasks.
4. **Deployment to `appliance-pi`:** Once validated, services are deployed to `appliance-pi` (`192.168.1.167`), which runs Alpine Linux with OpenRC. Package management uses `community.general.apk`, and service control uses `ansible.builtin.service` (no `systemd` units exist on this node).
5. **Logging:** Every mistake, root cause, and verified fix is recorded in `LESSONS.md` as a dated log entry, creating a persistent engineering knowledge base that prevents regression.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:44 UTC.*
