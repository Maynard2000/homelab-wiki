# Operational Runbooks & Future Roadmap

This page consolidates the standard operating procedures and forward-looking notes maintained under `~/homelab-iac/docs`. It is a single reading surface for four distinct concerns: how a new service is brought up on the cluster, how OtterWiki is relocated between hosts, how Raphael edits multi-file codebases safely through the Scout & Surgeon AST pipeline, and what the roadmap currently contains.

Everything below is transcribed from the canonical docs. Where a source document is empty or silent, that silence is stated explicitly rather than filled in.

---

## 1. Source Map

| Path | Subject | Content Status |
|---|---|---|
| `docs/runbooks/service-bringup-sop.md` | Service Bringup Standard Operating Procedure | Complete (purpose, pre-flight, procedure, verification/rollback, post-deployment hygiene) |
| `docs/runbooks/migrate-otterwiki.md` | OtterWiki migration between nodes | Complete (4 steps) |
| `docs/runbooks/scout-and-surgeon-ast-code-editing-workflow.md` | AST code-editing pipeline | Complete (overview + 5 stages) |
| `docs/LESSONS.md` | Persistent engineering log maintained by Raphael (`ai-master`) | Complete (quick reference rules + 3 log entries, all dated 2026-11-30) |
| `docs/future-projects.md` | Future projects | **Empty** — contains only the heading `# Future projects` |

---

## 2. Service Bringup Standard Operating Procedure

Source: `docs/runbooks/service-bringup-sop.md`

### Purpose & Scope

The SOP outlines the steps to bring up a new service on the homelab cluster. It applies to **all nodes and services that require manual setup**.

### Pre-Flight Checklist

Four gates must be cleared before any deployment work begins:

- **Node Selection** — choose a node based on the service requirements (e.g., CPU, RAM, GPU).
- **Memory/VRAM Budget** — ensure the node has sufficient resources.
- **Port Availability** — verify that the required ports are not in use.
- **Secrets Handling** — securely manage any secrets or credentials.

### Step-by-Step Procedure

1. **Select Node.** Based on the service requirements, select a node from the inventory. The SOP enumerates the following inventory targets:
   - `pihole`
   - `maynard-ThinkPad-P53`
   - `sandbox`
   - `ai-master`
   - `maynard-Z170N-Gaming-5`
   - `agx-orin`
   - `appliance`
   - `pi4-worker-01`
2. **Prepare Directory.** Create the service directory on the selected node, e.g. `/opt/<service>`.
3. **Deploy Service.** Use Ansible playbooks to deploy the service, e.g. `~/homelab-iac/playbooks/<service>.yml`.
4. **Start Service.** Ensure the service is started and enabled using the appropriate init system — **systemd or OpenRC**.
5. **Verify Service.** Check the service status and logs to ensure it is running correctly.

> **Why the init-system caveat matters:** the cluster is not homogeneous. `appliance-pi` runs Alpine Linux with `apk` + OpenRC and **no `systemd`**, using a busybox userland. Step 4 must therefore branch on the target node's init system rather than assuming `systemctl`.

### Verification & Rollback

- **Health Check:** run a health check command to verify the service is functioning.
- **Logs:** review the service logs for any errors or warnings.
- **Rollback:** if issues are found, roll back the service deployment and troubleshoot.

### Post-Deployment Hygiene

Three closing actions, in order:

1. **Git Commit** — commit the changes to the `homelab-iac` repository.
2. **Update Wiki** — link the runbook in `home.md` and update the `services/` section.
3. **Reindex** — run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index.

> **Why reindexing is part of the SOP:** the wiki is not only a human-readable surface; it is also the backing store for a Qdrant RAG index. A runbook that is committed to Git but never reindexed is invisible to retrieval, so the SOP treats reindexing as a deployment step rather than an optional chore.

---

## 3. Runbook: Migrate OtterWiki

Source: `docs/runbooks/migrate-otterwiki.md`

### Step 1 — Stop Container on Source

Run the following command on the source node to stop the OtterWiki container:

```bash
docker-compose -f /opt/otterwiki/docker-compose.yml down
```

### Step 2 — Sync Data with `rsync`

Use `rsync` to sync the `/opt/otterwiki/app-data/` directory to the target node, preserving container UIDs and group permissions:

```bash
rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/
```

> **Why `--numeric-ids` and `-aHAX`:** the flags are chosen specifically to preserve container UIDs and group permissions. Without `--numeric-ids`, `rsync` would resolve numeric IDs against the target's name database and could silently remap ownership, which breaks container volume permissions on the new host.

### Step 3 — Update Ansible Playbooks

Update the `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the **upstream IP** in `~/homelab-iac/playbooks/pihole.yml` with the new target node's IP. Verify the changes with:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

> **Why Pi-hole is in scope:** OtterWiki is reached at `http://wiki.home`, which implies a DNS/forwarding dependency. Moving the wiki host therefore requires the Pi-hole upstream IP to be repointed in the same change, or the hostname will resolve to a dead backend. The `--check --diff` dry run is the guard against applying a half-updated topology.

### Step 4 — Verify and Clean Up

After applying the playbooks, verify that `http://wiki.home` loads pages and logins correctly. Once verified, you can clean up the old host.

---

## 4. Runbook: Scout & Surgeon AST Code-Editing Workflow

Source: `docs/runbooks/scout-and-surgeon-ast-code-editing-workflow.md`

### Overview

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py` + `mapper_client.py`) allows Raphael to safely edit multi-file codebases — `~/lab-runner`, `~/homelab-iac`, and future edge/microcontroller repositories — across the 3-tier homelab cluster with **deterministic syntax and cross-file contract verification before any file is modified on disk**.

The core design principle is that the live repository is never the edit target. Edits are produced as verbatim `search`/`replace` hunks, applied to a throwaway copy, re-verified against the AST mapper, and only then surfaced for human approval.

### Pipeline Topology

| Stage | Role | Node | Endpoint / Port | Model |
|---|---|---|---|---|
| 1 | Map | `orin-nano` | `192.168.1.116:8003` — `POST /map` | not specified in source |
| 2 | Scout | `z170n` | `192.168.1.103:8080` | `Qwen2.5-Coder-14B` |
| 3 | Surgeon | `agx-orin` | `192.168.1.128:8080` | `Qwen2.5-32B` |
| 4 | Sandbox Verification & Staging | `ai-master` → `orin-nano` | `orin-nano:8003` `/map` | not specified in source |
| 5 | Human Approval Gate | `web.py` + `static/app.js` | `POST /api/approve-patch` | not specified in source |

> **Note on naming:** the runbook is titled a "3-Tier Execution Pipeline" but enumerates five stages. The three *tiers* are the inference/analysis nodes (`orin-nano`, `z170n`, `agx-orin`); stages 4 and 5 are the verification and approval layers that run on `ai-master` and the web UI.

### Stage 1 — Map (`orin-nano`, `192.168.1.116:8003`)

- `mapper_client.build_repo_tarball()` packages the live working directory **in memory**, excluding `.git`, `venv`, `__pycache__`, and `*.log`, and streams it to `POST /map`.
- `orin-nano` returns the compact Markdown **AST/Contract map** plus structured line spans.

> **Why in-memory tarballing:** excluding VCS history, virtual environments, caches, and logs keeps the payload small enough to be mapped in one request, while the in-memory approach avoids writing a temporary archive of the repository to disk.

### Stage 2 — Scout (`z170n`, `192.168.1.103:8080` — `Qwen2.5-Coder-14B`)

- Receives the compact map and the user task.
- Identifies **only the minimal target files and line ranges**, returning a structure of the form:

  ```json
  {"slices": [{"file": "...", "start_line": 10, "end_line": 45}]}
  ```

- `mapper_client.slice_lines()` extracts numbered code slices, **returning full files when a file is ≤ 140 lines** to preserve surrounding block context.

> **Why the 140-line threshold:** for small files, a narrow slice can cut a function or class in half and deprive the model of the block it is editing. Falling back to the whole file preserves context at negligible token cost.

### Stage 3 — Surgeon (`agx-orin`, `192.168.1.128:8080` — `Qwen2.5-32B`)

- Receives the Contract Map and the exact code slices.
- Generates **verbatim `search` / `replace` hunks**, returned as:

  ```json
  {"summary": "...", "edits": [...]}
  ```

- Includes a **1-shot automatic self-heal retry** if a search block fails to match on pass 1.

> **Why `search`/`replace` rather than whole-file rewrites:** verbatim hunks are verifiable. A hunk either matches the on-disk text exactly or it does not — there is no possibility of the model silently dropping unrelated code, which is the primary failure mode of full-file regeneration.

### Stage 4 — Sandbox Verification & Staging (`ai-master` → `orin-nano`)

- `verify_and_diff_edits()` copies the repository into a temporary directory (`/tmp/raphael_surgery_*`), applies edits using **whitespace-tolerant span matching** and **automatic indentation alignment**, and re-POSTs the patched tree to `orin-nano:8003/map`.
- **Rejects any patch that introduces a `PYTHON_SYNTAX_ERROR`** and reports any broken HTML/JS/FastAPI contracts.
- Writes verified unified diffs to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

> **Why re-map after patching:** the AST mapper is used as an oracle. Re-posting the patched tree lets the pipeline detect not just syntax breakage but *cross-file contract* breakage — HTML/JS/FastAPI interfaces that a single-file syntax check would never catch.

### Stage 5 — Human Approval Gate (`web.py` + `static/app.js`)

- Raphael renders the unified diff in the web UI with **Approve & Apply Patch** and **Discard** buttons (`POST /api/approve-patch`).
- Live repository files are **only** updated after explicit user approval, followed by automatic `reload_registry()` hot-reloading.

> **Why hot-reload after approval:** applying a patch to `~/lab-runner` changes the tool surface Raphael can invoke. `reload_registry()` ensures the running process picks up newly added or changed tools without a manual restart.

---

## 5. Cluster & Node Reference (as documented)

The following nodes, addresses, and roles appear across the docs. This table is a consolidation only — no additional specifications are asserted.

| Node | Address | Documented Role / Characteristics |
|---|---|---|
| `sandbox-pi` | `192.168.1.99` | ARM64 Raspberry Pi; container prototyping sandbox |
| `appliance-pi` | `192.168.1.167` | Alpine Linux (`apk` + OpenRC, no `systemd`, busybox userland) |
| `ai-master` | `192.168.1.102` | Control node where Raphael (`ai-master`) runs playbooks and delegates HTTP checks |
| `z170n` | `192.168.1.103:8080` | Scout tier — `Qwen2.5-Coder-14B` |
| `orin-nano` | `192.168.1.116:8003` | Map tier — AST/Contract mapper (`POST /map`) |
| `agx-orin` | `192.168.1.128:8080` | Surgeon tier — `Qwen2.5-32B` |

Additional inventory names referenced by the Service Bringup SOP but not given addresses in these docs: `pihole`, `maynard-ThinkPad-P53`, `sandbox`, `maynard-Z170N-Gaming-5`, `appliance`, `pi4-worker-01`.

---

## 6. Lessons Learned Log

Source: `docs/LESSONS.md` — a persistent engineering log maintained by Raphael (`ai-master`) during container prototyping on `sandbox-pi` (`192.168.1.99`) and deployments to `appliance-pi` (`192.168.1.167`).

### Quick Reference Rules

- **`sandbox-pi` (`192.168.1.99`):** ARM64 Raspberry Pi. Always verify container images support `linux/arm64`.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux (`apk` + OpenRC, no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`.
- **Inventory:** always verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99`.

### 2026-11-30 — Initial Sandbox Inventory Fix

- **Target Node:** `sandbox-pi` (`192.168.1.99`)
- **Issue / Mistake:** `/home/maynard/.hermes/inventories/sandbox/hosts.yml` used play-level list syntax and `ansible_connection: local`, risking local execution on `ai-master` instead of SSH to `.99`.
- **Root Cause & Fix:** Converted the inventory to standard YAML `all -> children -> sandbox / appliance` structure using SSH with `/home/maynard/.ssh/id_ed25519_homelab`.
- **Verified Working Pattern:** Always run `ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping` before running new staging playbooks.

### 2026-11-30 — Nginx Container Test & Reserved Port `8080` (`sandbox-pi`)

- **Target Node:** `sandbox-pi` (`192.168.1.99`)
- **Issue / Mistake:** Binding container port `80` to host port `8080` failed with `address already in use` on `sandbox-pi` because an existing `python3` service already listens on `0.0.0.0:8080`. Also, `ansible.builtin.docker_container` is invalid (must use `community.docker.docker_container`), and Docker port mappings must be `HOST:CONTAINER`.
- **Root Cause & Fix:** Switched the sandbox staging port to `8088:80` and delegated the `ansible.builtin.uri` HTTP check to `localhost` (`ai-master`) to verify end-to-end LAN reachability.
- **Verified Working Pattern:** Avoid port `8080` on `192.168.1.99`, use `community.docker.docker_container`, check `ss -tulpn` before assigning sandbox ports, and verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### 2026-11-30 — SSH Key & `host_vars` Precedence (`sandbox-pi`)

- **Target Node:** `sandbox-pi` (`192.168.1.99`)
- **Issue / Mistake:** Even after fixing `hosts.yml`, a leftover `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` file with `ansible_connection: local` overrode `hosts.yml` and ran playbooks on `ai-master` (`192.168.1.102`).
- **Root Cause & Fix:** Removed the stale `host_vars` override and installed `/home/maynard/.ssh/id_ed25519_homelab.pub` onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker are now active on `192.168.1.99`.
- **Verified Working Pattern:** Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH and execute Docker/Ansible tasks cleanly.

### Recurring Themes Across the Log

Three failure modes recur and are worth internalising as standing checks:

1. **Silent local execution.** Two of the three entries stem from `ansible_connection: local` taking effect when SSH was intended — once at play level in `hosts.yml`, once via a stale `host_vars` override. Because `host_vars` has higher precedence than group/host definitions in `hosts.yml`, a leftover override file will win. The `ansible ... -m ping` preflight is the cheap way to detect this before a playbook does real work.
2. **Port collisions on shared hosts.** `8080` is occupied on `192.168.1.99` by an existing `python3` service bound to `0.0.0.0`. Checking `ss -tulpn` before assigning a sandbox port is now a required step, and `8088` is the established sandbox staging port.
3. **Module namespace errors.** `ansible.builtin.docker_container` does not exist; the correct module is `community.docker.docker_container`. Similarly, Alpine package management on `appliance-pi` uses `community.general.apk`, and service management there uses `ansible.builtin.service` (OpenRC, not systemd).

---

## 7. Future Roadmap

`docs/future-projects.md` currently contains **only its top-level heading** (`# Future projects`). No projects, milestones, or target dates are recorded in that file, and none are asserted here.

The only forward-looking item present anywhere in `~/homelab-iac/docs` is in the Scout & Surgeon runbook, which states that the AST code-editing pipeline is intended for:

- `~/lab-runner`
- `~/homelab-iac`
- **future edge/microcontroller repositories**

That is the sole documented indication of planned expansion. Any further roadmap content should be added to `docs/future-projects.md` and then linked from this page.

---

---
*Auto-curated by Raphael (`agx-orin`) from Git on 2026-12-06 07:41 UTC.*
