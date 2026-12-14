# Ansible Deployment & Operational Runbooks

## Purpose & Architecture

Ansible is the primary configuration management and deployment engine for the homelab cluster. Playbooks live in `~/homelab-iac/playbooks/` and target nodes defined in `~/homelab-iac/inventory.ini`. The architecture follows a hub-and-spoke model: `ai-master` (`192.168.1.102`) acts as the Ansible control node, pushing configurations over SSH to edge nodes running diverse operating systems — from ARM64 Raspberry Pis to Alpine Linux appliances.

The system enforces a **Flux-Resilient Hardware Standard**: mutable hardware state (RAM size, DIMM counts, GPU models, `/dev/sd*` paths, NIC names like `enp9s0`) is never hardcoded in `profile_infra.yaml`, playbooks, or systemd units. The `profile_infra.yaml` file remains declarative for roles and intended services only.

Key playbooks in active use:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Provision AGX Orin node |
| `pihole.yml` | Deploy Pi-hole DNS |
| `sync-network-truth.yml` | Reconcile network state |
| `otterwiki.yml` | Deploy OtterWiki service |
| `remove-gpt-sovits.yml` | Tear down GPT-SoVITS |
| `deploy-ee-kanban.yml` | Deploy EE-Kanban (prod/dev) |

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py`) extends Ansible operations with a 3-tier AST code-editing workflow across the cluster. It maps AST/Web contracts on `orin-nano`, scouts target slices on `z170n`, drafts verified edits on `agx-orin`, and stages a unified diff for human approval before modifying any file on disk.

## Configuration & Components

### Inventory & Connection Rules

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be set to `ssh` — never `local` — when targeting remote nodes. A stale `host_vars` override file once silently forced playbooks to execute on `ai-master` instead of the intended remote target.

**Verified connection pattern:**

```bash
ansible -i inventory.ini <group> -m ping
```

Always run a ping test before executing staging playbooks.

### SSH Key Management

The homelab uses a dedicated key pair (`~/.ssh/id_ed25519_homelab`) for Ansible operations. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | Verify images support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | Use `community.general.apk`, no systemd |
| `infra-pi-01.home` | Alpine / OpenRC | Diskless; persist via `apkovl` overlay |

### Docker Module Usage

Always use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` syntax. Avoid port `8080` on `sandbox-pi` — a `python3` service already binds it. Use `8088` instead. Verify available ports with `ss -tulpn` before assigning.

## Deployment & Wiring

### EE-Kanban Dual-Instance Deployment

The EE-Kanban service runs a prod/dev split on `infra-pi-01.home`:

| Instance | Port | Workspace |
|---|---|---|
| Prod (`main` branch) | `8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop` branch) | `8089` | `/mnt/telemetry-data/kanban-dev` |

**Deploy commands:**

```bash
# Production
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Development
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

Ingress routes `kanban.home` → `https://maynard-homelab.dev` and `kanban-dev.home` → dev instance with an amber DEV banner.

### OpenRC Daemon Persistence

On diskless Alpine nodes, OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. This ensures services survive reboots on hardware without persistent root storage.

### Self-Healing PR Pipeline

The automated RCA (Root Cause Analysis) loop:

1. **Escalation** — Any task hitting `3/3 ESCALATED` triggers `worker.py` to classify `project` vs `harness` bugs.
2. **Snapshot** — For harness bugs, `replay_gate.snapshot_project_for_rca()` freezes project state under `/mnt/telemetry-data/kanban/rca_snapshots/<RCA_ID>/`.
3. **Branch & Test** — `rca_ops.run_harness_pr_pipeline()` checks out `fix/<rca-id>`, patches the modular file, and runs `pytest -v`.
4. **Live Dev Replay** — Syncs patched code to `/opt/ee-kanban-runner-dev`, restarts services via scoped `sudoers`, loads the frozen snapshot, and verifies the failing task reaches `Done`.
5. **PR & Merge** — Opens a GitHub PR via `GITHUB_TOKEN` (stored at `/mnt/telemetry-data/kanban/.github_env`, mode `0600`). Human reviews, merges to `main`, then deploys prod.

### Common Deployment Gotchas

- **`pkill -f` self-termination**: Remote `pkill -f 'http.server 8095'` kills its own SSH shell. Fix: pass a Python snippet via `stdin` that filters `int(p) != os.getpid()`.
- **`scp -r` on `.git/objects`**: Read-only `0444` files cause exit code `1`/`255`. Fix: stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors. Fix: use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Fix: strip `[`/`]`, split on `,`, write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### HTTP Verification Pattern

Delegate HTTP checks to `localhost` (`ai-master`) to verify end-to-end LAN reachability:

```yaml
- name: Verify service is up
  ansible.builtin.uri:
    url: "http://{{ target_host }}:{{ target_port }}"
  delegate_to: localhost
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes |
| **IaC** | Infrastructure as Code — managing servers and

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:40 PM EST.*
