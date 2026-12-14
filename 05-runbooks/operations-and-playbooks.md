# Ansible Deployment & Operational Runbooks

## Purpose & Architecture

Ansible serves as the primary configuration management and deployment engine for the homelab cluster. Playbooks live in `~/homelab-iac/playbooks/` and target nodes defined in `~/homelab-iac/inventory.ini`. The architecture follows a hub-and-spoke model: `ai-master` (`192.168.1.102`) acts as the Ansible control node, pushing configurations over SSH to edge nodes running diverse operating systems — from ARM64 Raspberry Pis to Alpine Linux appliances.

The system enforces a **Flux-Resilient Hardware Standard**: mutable hardware state (RAM size, DIMM counts, GPU models, `/dev/sd*` paths, NIC names like `enp9s0`) is never hardcoded in `profile_infra.yaml`, playbooks, or systemd units. The `profile_infra.yaml` file remains declarative for roles and intended services only.

Key playbooks in active use:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Provision AGX Orin node |
| `pihole.yml` | Deploy Pi-hole DNS |
| `sync-network-truth.yml` | Reconcile network state |
| `otterwiki.yml` | Deploy OtterWiki service |
| `remove-gpt-sovits.yml` | Tear down GPT-SoVITS |

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py`) extends Ansible operations with a 3-tier AST code-editing workflow across the cluster. It maps AST/Web contracts on `orin-nano`, scouts target slices on `z170n`, drafts verified edits on `agx-orin`, and stages a unified diff for human approval before modifying any file on disk.

## Configuration & Components

### Inventory & Connection Rules

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be `local` only on the control node itself — never on remote targets. A stale `host_vars/sandbox-pi.yml` file once overrode `hosts.yml` and silently ran playbooks on `ai-master` instead of the intended target.

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | SSH key: `id_ed25519_homelab` |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Pi, Docker |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC |

**Pre-flight check:** Always run `ansible -i <inventory> <group> -m ping` before executing new playbooks.

### SSH Key Management

Passwordless SSH is established via `ssh-copy-id` using `/home/maynard/.ssh/id_ed25519_homelab.pub`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Docker & Port Conventions

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- Port mappings follow `HOST:CONTAINER` order.
- Avoid port `8080` on `sandbox-pi` — a `python3` service already binds it. Use `8088` instead.
- Check `ss -tulpn` before assigning sandbox ports.
- Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### Alpine Linux Targets

`appliance-pi` runs Alpine with `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` for packages and `ansible.builtin.service` for service management. Diskless Alpine nodes require deploy keys on persistent mounts (e.g., `/mnt/telemetry-data/kanban/.ssh/`) and explicit `StrictHostKeyChecking` options since `HOME` may be unset in OpenRC daemons.

## Deployment & Wiring

### Playbook Execution

Standard invocation:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/<playbook>.yml --check --diff
```

Use `--check --diff` for dry runs before applying. For OtterWiki migrations, update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with a check run before executing.

### Service Migration Pattern (OtterWiki)

1. Stop container on source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update playbooks (`otterwiki.yml`, `pihole.yml`) with new target IP.
4. Verify `http://wiki.home` loads correctly, then decommission old host.

### EE Kanban Deployment Gotchas

- **`scp -r` fails on `.git/objects`** (read-only `0444` files). Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote `pkill` can kill its own SSH shell. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors occur. Use `ansible -m script` or `blockinfile` instead of inline `-a` strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Scout & Surgeon Workflow

When editing code or UI files in `lab-runner` or `homelab-iac`, invoke `scout_and_surgery(repo="...", task="<spec>")`. The pipeline maps contracts on `orin-nano`, scouts on `z170n`, drafts verified edits on `agx-orin`, and presents a unified diff for human approval (`Approve & Apply Patch`) before any file is modified on disk.

### Ticket Hygiene

All resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking. Large tool outputs are spooled and secrets are redacted automatically (`lab-runner` `2c57f61`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **IaC** | Infrastructure as Code — managing servers via declarative config files instead of manual setup. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) to IP addresses. |
| **NIC** | Network Interface Card — physical or virtual network hardware; named `enp9s0`, `eth0`, etc. |
| **OpenRC** | A lightweight init system used by Alpine Linux as an alternative to `systemd`. |
| **`apk`** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` or `dnf`). |
| **`rsync`** | A file synchronization tool that copies only changed data, preserving permissions and attributes. |
| **`host_vars`** | Per-host variable files in Ansible that override group-level settings; can silently redirect playbooks if misconfigured. |
| **`delegate_to`** | An

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:22 AM EST.*
