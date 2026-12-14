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

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py`) extends Ansible operations with a 3-tier AST code-editing workflow across the cluster, enabling safe multi-file edits with syntax and contract verification before any file is modified on disk.

## Configuration & Components

### Inventory & Connection Rules

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be `local` only on the control node itself — never on remote targets. Stale `host_vars/` files can silently override `hosts.yml` settings and cause playbooks to execute on `ai-master` instead of the intended remote node.

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | SSH key: `id_ed25519_homelab` |
| `sandbox-pi` (`192.168.1.99`) | Staging / sandbox | ARM64 Pi, Docker |
| `appliance-pi` (`192.168.1.167`) | Edge appliance | Alpine, OpenRC, `apk` |

### SSH & Known-Hosts Hygiene

When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`. Passwordless SSH using `/home/maynard/.ssh/id_ed25519_homelab` is required for all targets.

### Alpine Linux Specifics

`appliance-pi` runs Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` for package management and `ansible.builtin.service` for service control. Docker containers on ARM64 nodes (`sandbox-pi`) must use images that support `linux/arm64`.

### Docker Module Naming

`ansible.builtin.docker_container` is invalid — always use `community.docker.docker_container`. Docker port mappings follow `HOST:CONTAINER` syntax. Avoid port `8080` on `sandbox-pi` (`192.168.1.99`) — it is occupied by an existing `python3` service.

## Deployment & Wiring

### Pre-Flight Verification

Before running any new playbook against a target, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

Check open ports on target nodes with `ss -tulpn` before assigning new service ports.

### OtterWiki Migration Runbook

1. **Stop container on source:** `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync data:** `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. **Update playbooks:** Edit `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`. Verify with `ansible-playbook --check --diff`.
4. **Verify:** Confirm `http://wiki.home` loads pages and logins correctly.

### EE Kanban Deployment Gotchas

The `ee-kanban` service deploys onto diskless Alpine (`infra-pi-01.home:8088`) backed by `/mnt/telemetry-data/kanban`. Key lessons:

- **OpenRC `HOME` issue:** Background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mount and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` on `.git` dirs:** Overwriting read-only `.git/objects/*` (`0444`) fails. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination:** Remote `pkill` matches its own SSH shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `subprocess.Popen(..., start_new_session=True)`.
- **Caddy `{uri}` in Ansible `-a` strings:** Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts` format:** Output is unquoted bracketed items, not valid JSON. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Scout & Surgeon Workflow

When editing code or UI files in `lab-runner` or `homelab-iac`, invoke `scout_and_surgery(repo="...", task="<spec>")`. The pipeline maps AST/Web contracts on `orin-nano`, scouts target slices on `z170n`, drafts verified edits on `agx-orin`, and stages a unified diff for human approval before modifying any file.

### Runbook Documentation

Operational runbooks are stored in `homelab-iac/docs/runbooks/` and are watched by `_wiki_planner.py` for automatic wiki updates. The `iac_gate.py` script validates inventory and infrastructure changes before deployment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **DNS** | Domain Name System — translates domain names to IP addresses; Pi-hole acts as a DNS sinkhole |
| **OS** | Operating System |
| **RAM** | Random Access Memory |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **GPU** | Graphics Processing Unit |
| **NIC** | Network Interface Card |
| **YAML** | YAML Ain't Markup Language — human-readable data serialization format used in Ansible inventories |
| **JSON** | JavaScript Object Notation — lightweight data-interchange format |
| **AST** | Abstract Syntax Tree — parse tree of code used by Scout & Surgeon for safe edits |
| **UID/GID** | User ID / Group ID — numeric identifiers for file ownership in Linux |
| **TLD** | Top-Level Domain — e.g., `.home` in `wiki.home` |
| **OpenRC**

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:12 PM EST.*
