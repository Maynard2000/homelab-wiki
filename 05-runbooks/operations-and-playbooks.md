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

### Module & Collection Pitfalls

- **Docker modules:** Use `community.docker.docker_container`, not `ansible.builtin.docker_container` (which does not exist).
- **Alpine packages:** Use `community.general.apk` and `ansible.builtin.service` (OpenRC, no `systemd`).
- **ARM64 images:** Always verify container images support `linux/arm64` before deploying to Raspberry Pi nodes.
- **Port mappings:** Docker port syntax is `HOST:CONTAINER`. Avoid port `8080` on `sandbox-pi` — a `python3` service already binds it. Use `8088:80` instead.

### `profile_infra.yaml`

This file is the declarative source of truth for node roles and intended services. The `_wiki_planner.py` tooling reads it to generate per-node wiki stubs. It must never contain hardware-specific mutable state.

## Deployment & Wiring

### Playbook Execution

Run playbooks from `ai-master` against the inventory:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/<name>.yml
```

Use `--check --diff` for dry runs before applying changes.

### Service Bringup Patterns

**Container-based services** (e.g., OtterWiki): Deploy via `docker-compose` on the target node. Migrations follow a stop → `rsync -aHAX --numeric-ids` → update playbook hosts → verify workflow.

**DNS & routing** (`pihole.yml`): Pi-hole v6 uses `dns.hosts` format. The `pihole-FTL --config dns.hosts` command prints unquoted bracketed items that break `json.loads()`. The fix strips brackets, splits on commas, and writes back as a proper JSON array.

**Caddy redirects:** Never pass `{uri}` inside `ansible -m shell -a` strings — Jinja2 will interpret it. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.

### Known Hosts & SSH Troubleshooting

When a node's IP changes, remove the stale key:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R <ip>
```

Then verify via `discover_nodes` (which updates `inventory.json`) and commit with `git_sync`.

### Diskless Alpine Considerations

For diskless Alpine nodes (e.g., `infra-pi-01`), OpenRC background processes fail if `HOME` is unset or `/.ssh/known_hosts` is unwritable. Store deploy keys on the persistent mSATA mount and pass explicit `-o StrictHostKeyChecking` options.

### File Sync Over SSH

Copying git-initialized directories via `scp -r` fails on subsequent deploys because `.git/objects/*` files are read-only (`0444`). Stream files instead:

```bash
tar --exclude=.git -cf - -C <src> . | ssh <target> tar -xf - -C <dst>
```

### Verification from Control Node

Delegate HTTP checks to `localhost` (`ai-master`) to verify end-to-end LAN reachability:

```yaml
- name: Verify service
  ansible.builtin.uri:
    url: "http://{{ target_ip }}:{{ port }}"
  delegate_to: localhost
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **DNS** | Domain Name System — translates domain names to IP addresses; Pi-hole acts as a DNS sinkhole |
| **YAML** | YAML Ain't Markup Language — human-readable data serialization format used in Ansible inventories and playbooks |
| **Jinja2** | Templating engine used by Ansible for dynamic variable interpolation in playbooks |
| **OpenRC** | Dependency-based init system used by Alpine Linux (replaces `systemd`) |
| **`apk`** | Alpine Package Keeper — the package manager for Alpine Linux |
| **`rsync`** | Remote sync utility that efficiently transfers and synchronizes files between hosts |
| **Hub-and-spoke** | Network topology where a central node (`ai-master`) controls and distributes config to edge nodes |
| **Flux-Resilient Standard** | Design principle: never hardcode mutable hardware identifiers; keep configs declarative and portable |
| **Scout & Surgeon** | Multi-node AST editing pipeline: scout targets, draft edits, stage diffs for human approval |
| **`host_vars`** | Ansible mechanism for per-host variable overrides; can silently override inventory settings if stale |
| **`delegate_to`** | Ansible directive to run a task on a different host than the current play target |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:31 AM EST.*
