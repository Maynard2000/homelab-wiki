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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be `local` only on the control node itself — never on remote targets. A stale `host_vars/sandbox-pi.yml` override once caused playbooks to execute locally on `ai-master` instead of SSH-ing to the target.

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Raspberry Pi |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine Linux, OpenRC |

SSH keys use `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox nodes. If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Module & Collection Pitfalls

Several Ansible module gotchas have been documented:

- **Docker containers**: Use `community.docker.docker_container`, not `ansible.builtin.docker_container` (which does not exist).
- **Alpine packages**: Use `community.general.apk` and `ansible.builtin.service` — Alpine uses `apk` + OpenRC, not `systemd`.
- **Port mappings**: Docker port mappings follow `HOST:CONTAINER` order.
- **Caddy `{uri}` in shell strings**: Passing `redir https://...{uri}` inside `ansible -m shell -a` triggers Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.

### Reserved Ports & Pre-Flight Checks

Port `8080` on `sandbox-pi` (`192.168.1.99`) is occupied by an existing `python3` service. Always run `ss -tulpn` before assigning sandbox ports. The staging port for sandbox containers is `8088`. HTTP endpoint verification is delegated to `localhost` (`ai-master`) via `delegate_to: localhost` to confirm end-to-end LAN reachability.

## Deployment & Wiring

### Pre-Flight Verification

Before running any new playbook against a staging node, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH reachability and correct `ansible_connection` settings before any destructive operations.

### Container Deployment Pattern

When deploying containers to sandbox nodes:

1. Verify container images support `linux/arm64` (for Raspberry Pi targets).
2. Check available ports with `ss -tulpn`.
3. Use `community.docker.docker_container` with correct `HOST:CONTAINER` port mapping.
4. Delegate HTTP health checks to `localhost` via `delegate_to: localhost`.

### Service Migration (OtterWiki Example)

The `migrate-otterwiki` runbook follows a four-step process:

1. **Stop** the container on the source node (`docker-compose down`).
2. **Sync** data via `rsync -aHAX --numeric-ids` to preserve UIDs/GIDs.
3. **Update** `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`, then verify with `--check --diff`.
4. **Verify** that `http://wiki.home` loads correctly, then clean up the old host.

### EE Kanban Deployment

The `ee-kanban` service deploys onto diskless Alpine (`infra-pi-01.home:8088`) backed by `/mnt/telemetry-data/kanban`. Key operational lessons:

- **OpenRC `HOME` issue**: Background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mSATA mount and pass explicit `-o StrictHostKeyChecking` options.
- **Git directory copying**: `scp -r` fails on read-only `.git/objects/*` files. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Remote `pkill` can kill its own SSH shell. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches processes with `start_new_session=True`.

### Pi-hole DNS Configuration

Pi-hole v6 changed the `dns.hosts` format to unquoted bracketed output, breaking `json.loads()`. The fix strips `[`/`]`, splits on `,`, and writes back via `pihole-FTL --config dns.hosts '<json_array>'`. The `playbooks/pihole.yml` file is the source of truth for DNS entries.

### Flux-Resilient Standard in Practice

All playbooks and `profile_infra.yaml` must remain free of hardware-specific paths or identifiers. Node discovery is handled dynamically. The `iac_gate.py` tooling and `_wiki_planner.py` read `profile_infra.yaml` to enumerate nodes by hostname and metadata, ensuring the declarative file drives automation without embedding mutable state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NIC** | Network Interface Controller — hardware (or virtual) network hardware; names like `enp9s0` are mutable and must not be hardcoded. |
| **OpenRC** | A dependency-based init system used by Alpine Linux, replacing `systemd`. |
| **RAG** | Retrieval-Augmented Generation — a technique combining document retrieval with LLM generation for grounded answers. |
| **SSH** | Secure Shell — cryptographic protocol for remote terminal access and command execution. |
| **TLA** | Three-Letter Acronym — an abbreviation formed

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:49 AM EST.*
