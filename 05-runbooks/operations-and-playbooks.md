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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be `local` only on the control node itself — never on remote targets. Stale `host_vars/` files can silently override `hosts.yml` settings and cause playbooks to execute locally on `ai-master` instead of reaching the intended remote node.

**Verified connection pattern:** Always run `ansible -i <inventory> <group> -m ping` before executing new staging playbooks.

### Node-Specific Constraints

| Node | OS / Quirk |
|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi; verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine; `apk` + OpenRC, no `systemd` |
| `ai-master` (`192.168.1.102`) | Control node; SSH key source |

For Alpine nodes, use `community.general.apk` and `ansible.builtin.service` (not `systemd` modules). Docker tasks require `community.docker.docker_container` — the `ansible.builtin.docker_container` module does not exist.

### SSH Key Management

The homelab SSH key pair (`/home/maynard/.ssh/id_ed25519_homelab`) is distributed to all target nodes via `ssh-copy-id`. Passwordless `sudo` and Docker access are confirmed on `sandbox-pi` and `appliance-pi`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Port Assignments & Gotchas

Port `8080` on `sandbox-pi` is occupied by an existing `python3` service. Use `8088` for sandbox staging. Docker port mappings follow `HOST:CONTAINER` syntax. Always check `ss -tulpn` before assigning new ports.

### Pi-hole DNS Configuration

Pi-hole v6's `dns.hosts` format prints unquoted bracketed items that break `json.loads()`. The fix: strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as the source of truth for DNS entries.

### Caddy & Jinja2 Conflicts

Passing `redir https://...{uri}` inside `ansible -m shell -a` triggers Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings containing `{uri}`.

## Deployment & Wiring

### Running Playbooks

Execute against a target group with dry-run verification:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

### OtterWiki Migration Procedure

1. Stop container on source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify with `--check --diff`, then apply. Confirm `http://wiki.home` loads correctly.

### EE Kanban Deployment

Deploys onto diskless Alpine (`infra-pi-01.home:8088`) backed by `/mnt/telemetry-data/kanban`. SSH prototype staging targets `sandbox.home:8095`. The Alpine `apkovl` overlay persists on `pihole.home`. DNS routes `kanban.home` → `https://maynard-homelab.dev`.

**Diskless Alpine gotcha:** OpenRC background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mSATA mount and pass `-o StrictHostKeyChecking=no` explicitly.

**Git directory copying:** `scp -r` fails on subsequent deploys due to read-only `.git/objects/*` files. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.

### Scout & Surgeon Workflow

Invoke via `scout_and_surgery(repo="...", task="<clear spec>")`. The pipeline produces a unified diff staged for human approval (`Approve & Apply Patch`) — no file is modified without explicit sign-off. This prevents accidental breakage during multi-file AST edits across the cluster.

### Ticket Lifecycle

Resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking. This is enforced as a guardrail in the `lab-runner` tooling.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **DNS** | Domain Name System — translates human-readable hostnames to IP addresses |
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files |
| **YAML** | Yet Another Markup Language — human-readable data format used for Ansible inventories and configs |
| **Jinja2** | Templating engine used by Ansible to interpolate variables into playbooks and configs |
| **OpenRC** | Init system used by Alpine Linux (alternative to `systemd`) |
| **apkovl** | Alpine Package Overlay — a persistent layer storing packages/configs on diskless Alpine installs |
| **rsync** | Remote Sync — efficiently transfers and synchronizes files between hosts, preserving permissions |
| **Hub-and-spoke** | Network topology where one central node (hub) manages all connections to peripheral nodes (spokes) |
| **Flux-Resilient** | Design principle: never hardcode hardware details that can change; discover them at

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:14 AM EST.*
