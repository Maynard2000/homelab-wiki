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

**Key constraint:** `sandbox-pi` is ARM64, so every container image must support `linux/arm64`. `appliance-pi` runs Alpine Linux with `apk` and OpenRC — there is no `systemd`, and the userland is busybox-based. Ansible tasks targeting `appliance-pi` must use `community.general.apk` for package management and `ansible.builtin.service` for service control.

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
- HTTP verification was delegated to `localhost` (`ai-master`) using `delegate_to: localhost` with `ansible.builtin.uri` to confirm end-to-end LAN reachability.

**Verified pattern:** Avoid port `8080` on `192.168.1.99`. Always run `ss -tulpn` before assigning sandbox ports. Verify HTTP endpoints from `ai-master` via delegation.

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** Even after fixing `hosts.yml`, a stale file at `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` contained `ansible_connection: local`. This `host_vars` override took precedence over the group-level settings and silently ran playbooks on `ai-master` (`192.168.1.102`) instead of the intended target.

**Fix:** The stale `host_vars` override was removed. The SSH public key `/home/maynard/.ssh/id_ed25519_homelab.pub` was installed onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker access are now active on `sandbox-pi`.

**Verified pattern:** Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH and execute Docker and Ansible tasks cleanly.

---

## Quick Reference Rules

These rules are distilled from the log entries and serve as a pre-flight checklist:

| Rule | Detail |
|:---|:---|
| **ARM64 check** | Always verify container images support `linux/arm64` for `sandbox-pi` |
| **Alpine specifics** | Use `community.general.apk` and `ansible.builtin.service` on `appliance-pi` (no `systemd`) |
| **SSH, never local** | Verify `ansible_connection` is `SSH` before running playbooks against `192.168.1.99` |
| **Port 8080 is taken** | Use `8088` or another free port on `sandbox-pi`; check with `ss -tulpn` |
| **Docker module** | Use `community.docker.docker_container`, not `ansible.builtin.docker_container` |
| **host_vars precedence** | `host_vars/` files override `hosts.yml` group variables — audit both |
| **Pre-flight ping** | Run `ansible -i <inventory> <group> -m ping` before any new playbook |

---

## Future Roadmap

The file `future-projects.md` in the `homelab-iac` repository currently exists as a placeholder with no documented projects. It is positioned within the repository alongside the main `README.md` and `LESSONS.md`, ready to capture planned work as the homelab evolves.

Based on the broader homelab architecture documented elsewhere, the infrastructure follows a **Git-first IaC philosophy** where all worker services are provisioned declaratively via Ansible playbooks in `~/homelab-iac` and inspected/committed to Git before execution. The control plane on `ai-master` handles tool registries and state management — never heavy model weights or vector databases. Inference is tiered: everyday queries run at high token rates on dedicated discrete VRAM (`z170n`), while complex planning escalates to a 32B reasoning model on `agx-orin`. All services — voice transcription, DSP speech synthesis, semantic RAG search, and LLM inference — run 100% locally on the LAN and over Tailscale HTTPS.

The lessons captured in this log directly support that roadmap by ensuring that sandbox experiments on `sandbox-pi` are reproducible, correctly targeted, and free of the configuration pitfalls (connection overrides, port conflicts, module naming) that were encountered and resolved.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:49 UTC.*
