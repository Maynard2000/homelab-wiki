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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be `local` only on the control node itself — never on remote targets. A stale `host_vars/sandbox-pi.yml` override once caused playbooks to execute locally on `ai-master` instead of SSH-ing to `sandbox-pi` (`192.168.1.99`).

**Verified connection pattern:**

| Node | Role | Connection |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | `local` |
| `sandbox-pi` (`192.168.1.99`) | ARM64 test target | SSH |
| `appliance-pi` (`192.168.1.167`) | Alpine appliance | SSH |

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox targets. Always verify connectivity before running playbooks:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### Node-Specific Constraints

- **`sandbox-pi` (`192.168.1.99`):** ARM64 — always verify container images support `linux/arm64`. Port `8080` is reserved (occupied by a `python3` service); use `8088` or higher for staging.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` for packages and `ansible.builtin.service` for service management.
- **Diskless Alpine nodes:** OpenRC background processes lack `HOME`; store deploy keys on persistent mounts (e.g., `/mnt/telemetry-data/`) and pass explicit `-o StrictHostKeyChecking` flags.

### Module Gotchas

- Docker containers require `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- Docker port mappings follow `HOST:CONTAINER` order.
- Caddy `{uri}` inside `ansible -m shell -a` triggers Jinja2 errors — use `ansible -m script` or `blockinfile` instead.
- Pi-hole v6 `dns.hosts` output is unquoted bracketed syntax; strip brackets and split on commas before JSON parsing.

## Deployment & Wiring

### Playbook Execution

Run playbooks from `ai-master` against the inventory:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/<playbook>.yml
```

Use `--check --diff` for dry-run validation before applying changes (especially for migrations like OtterWiki).

### Service Migration Pattern (OtterWiki Example)

1. Stop container on source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`
4. Validate with `--check --diff`, then apply
5. Verify `http://wiki.home` loads correctly

### Project Deployment via `tar` Over SSH

For git-initialized projects, avoid `scp -r` (fails on read-only `.git/objects`). Stream instead:

```bash
tar --exclude=.git -cf - -C <src> . | ssh <target> tar -xf - -C <dst>
```

### HTTP Verification

Delegate HTTP checks to `localhost` (`ai-master`) to verify end-to-end LAN reachability:

```yaml
- name: Verify endpoint
  ansible.builtin.uri:
    url: "http://{{ target_ip }}:{{ port }}"
  delegate_to: localhost
```

### Known Hosts Maintenance

When a node's IP changes, remove the stale entry on `ai-master`:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R <ip>
```

Then verify via `discover_nodes` (updating `inventory.json`) and commit with `git_sync`.

### Ticket Hygiene

All resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic editing |
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled definitions |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **YAML** | YAML Ain't Markup Language — human-readable data format used for inventories and configs |
| **Jinja2** | Templating engine used by Ansible for dynamic variable interpolation in playbooks |
| **OpenRC** | Lightweight init system used by Alpine Linux (alternative to systemd) |
| **APK** | Alpine Package Keeper — package manager for Alpine Linux |
| **rsync** | Remote sync tool that efficiently transfers files preserving permissions and attributes |
| **hub-and-spoke** | Architecture where one central node (hub) manages all remote nodes (spokes) |
| **Flux-Resilient Standard** | Design principle: never hardcode mutable hardware facts; keep configs declarative |
| **Scout & Surgeon** | Multi-node AST editing pipeline: scout targets, draft edits, stage diffs for approval |
| **`--check --diff`** | Ansible dry-run flags that show what would change without applying anything |
| **`delegate_to: localhost`** | Ansible directive to run a task on the control node instead of the target |
| **`host_vars`** | Per-host variable files that override group-level settings (can cause precedence bugs) |

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:46 AM EST.*
