# Raphael Tool Registry

This page is the authoritative index of every tool currently registered in the Raphael toolchain. It is a direct transcription of the Extracted Tool Catalog — **26 registered tools** — followed by functional groupings and the tier-routing logic that decides which model tier handles a given request.

---

## Complete Tool Catalog

Total registered tools: **26**

| Tool File | `TOOL_NAME` | `run()` Signature | Description |
| :--- | :--- | :--- | :--- |
| `audit_node.py` | `audit_node` | `run(hostname)` | Runs a safe read-only baseline and disk audit on a target node from inventory.json (checks OS/packages/services on Alpine, or partition layout, top disk consumers, and Docker df on Debian/Ubuntu). Args: {hostname} |
| `check_docker.py` | `check_docker` | `run()` | Checks the status of Docker service and lists running containers on all cluster nodes. Args: {} |
| `cluster_health.py` | `cluster_health` | `run()` | Run a fast, role-aware health check across all cluster nodes in inventory.json. |
| `cluster_temps.py` | `cluster_temps` | `run()` | Report CPU and GPU temperatures in Celsius across all discovered cluster nodes in inventory.json. |
| `cluster_uptime.py` | `cluster_uptime` | `run()` | Reports uptime and 1-minute load average across all nodes in inventory.json. |
| `create_tool.py` | `create_tool` | `run(tool_name, spec)` | ONLY call when the user explicitly asks to create, build, or make a new tool. Drafts a read-only homelab tool and stages it for approval. Args: {"tool_name": "<snake_case_name>", "spec": "<what the tool should do>"}. |
| `curate_wiki.py` | `curate_wiki` | `run(force, prune)` | Regenerate OtterWiki (wiki.home) pages from Git using agx-orin and prune stale pages. Args: {"force": false, "prune": true}. |
| `discover_nodes.py` | `discover_nodes` | `run()` | Scan the local LAN to discover SSH-accessible cluster nodes, detect their OS, init system, hardware, RAM, GPU, and Docker status, and update inventory.json and inventory.md. |
| `fetch_url.py` | `fetch_url` | `run(url)` | Fetch and extract readable plain text from a specific http/https URL. Args: {"url": "<https://...>"}. |
| `git_sync.py` | `git_sync` | `run(repo, message)` | Stage, commit, and push changes in an allowed local repo ("raphael" or "homelab-iac"). Args: {"repo": "<raphael\|homelab-iac>", "message": "<commit_message>"}. |
| `rag_search.py` | `rag_search` | `run(query)` | Semantic vector search across homelab-iac playbooks/docs and OtterWiki (wiki.home) stored in Qdrant on orin-nano. Use for architecture questions, runbooks, IP/port layouts, and past notes. Args: {query} |
| `read_file.py` | `read_file` | `run(path)` | Read a local text/Markdown/YAML/Python file inside ~/lab-runner or ~/homelab-iac. Args: {"path": "~/homelab-iac/files/raphael-mapper/README.md"} |
| `read_inventory.py` | `read_inventory` | `run()` | List all known cluster machines, their IPs, OS, hardware, RAM, and GPUs from inventory.json. |
| `remember_fact.py` | `remember_fact` | `run(fact, confidence, evidence)` | Stage a learned behavioral inference or preference into profile_user.yaml for operator approval. Args: {"fact": "<rule>", "confidence": "<low\|medium\|high>", "evidence": "<context>"} |
| `repo_map.py` | `repo_map` | `run(repo)` | Inspect the full file list, Python AST functions/routes, web contracts, and YAML/JSON config keys of a local repository. Args: {"repo": "lab-runner" \| "homelab-iac"} |
| `restart_service.py` | `restart_service` | `run(service, confirmed)` | Restart an allowlisted service ("raphael-web") after patches. Args: {"service": "raphael-web", "confirmed": true}. Ask operator confirmation first. |
| `save_skill.py` | `save_skill` | `run(title, steps)` | Appends a validated multi-step runbook or workflow to SKILLS.md for future reuse. Only call when the user explicitly asks to save a skill or runbook. Args: {title, steps} |
| `scout_and_surgery.py` | `scout_and_surgery` | `run(repo, task)` | Map a repository via orin-nano AST mapper, scout target line ranges on z170n (14B), draft verified multi-file patches on agx-orin (32B), and stage a unified diff for user approval. Args: {"repo": "lab-runner" \| "homelab-iac", "task": "description of code change"} |
| `stage_netboot.py` | `stage_netboot` | `run(**kwargs)` |  |
| `sync_rag.py` | `sync_rag` | `run(reset)` | Rebuild or incrementally update the Qdrant RAG index on orin-nano from canonical Git files (homelab-iac & lab-runner), skipping unchanged files. |
| `vision_analyze.py` | `vision_analyze` | `run(image_path, question)` | Analyze a local image, terminal screenshot, or technical diagram using Qwen2.5-VL-7B on agx-orin. Args: image_path (str), question (str, optional). |
| `web_search.py` | `web_search` | `run(query)` | Search the public web for up-to-date documentation, releases, or troubleshooting info. Args: {"query": "<search_terms>"}. |
| `wiki_manage.py` | `wiki_manage` | `run(action, src, dst)` | Move/rename or delete Markdown pages in http://wiki.home (committed to Git on sandbox), or trigger a Qdrant RAG re-index after refactoring. Args: {"action": "move\|delete\|reindex", "src": "<old_path.md>", "dst": "<new_path.md>"}. |
| `wiki_read.py` | `wiki_read` | `run(page)` | List all Markdown pages in http://wiki.home or read a specific page. Args: {"page": "<optional_relative_path.md>"}. |
| `wiki_search.py` | `wiki_search` | `run(keyword)` | Read-only keyword search across all .md pages in the OtterWiki repository on sandbox. Returns matching snippets only; never trigger provisioning or cluster changes after searching. Args: {keyword} |
| `wiki_write.py` | `wiki_write` | `run(page, content)` | Create or update a Markdown page in http://wiki.home and commit it to Git. Args: {"page": "<relative_path.md>", "content": "<markdown_text>"}. |

> **Note:** `stage_netboot.py` is registered with a `run(**kwargs)` signature but carries **no description** in the catalog. It is the only entry in the registry that is undocumented; treat its argument contract as unknown until it is annotated.

---

## Functional Groupings

### 1. Node & Cluster Observability (7 tools)

Read-only telemetry and inventory work against the machines listed in `inventory.json`.

| Tool | Role |
| :--- | :--- |
| `discover_nodes.py` | LAN scan → detects OS, init system, hardware, RAM, GPU, Docker; writes `inventory.json` and `inventory.md` |
| `read_inventory.py` | Lists known machines, IPs, OS, hardware, RAM, GPUs from `inventory.json` |
| `cluster_health.py` | Fast, role-aware health check across all nodes |
| `cluster_uptime.py` | Uptime + 1-minute load average across all nodes |
| `cluster_temps.py` | CPU and GPU temperatures in Celsius across all nodes |
| `check_docker.py` | Docker service status + running containers on all nodes |
| `audit_node.py` | Per-host baseline/disk audit; branches on Alpine (OS/packages/services) vs Debian/Ubuntu (partitions, top disk consumers, Docker df) |

`discover_nodes.py` is the **producer** of the inventory; the other six are **consumers** of it.

### 2. Repository & Version Control (4 tools)

| Tool | Role |
| :--- | :--- |
| `read_file.py` | Read text/Markdown/YAML/Python inside `~/lab-runner` or `~/homelab-iac` |
| `repo_map.py` | Full file list, Python AST functions/routes, web contracts, YAML/JSON config keys |
| `scout_and_surgery.py` | Multi-model patch pipeline: orin-nano AST mapper → z170n (14B) line-range scouting → agx-orin (32B) verified multi-file patch → staged unified diff |
| `git_sync.py` | Stage, commit, push in the allowlisted repos `raphael` or `homelab-iac` |

### 3. OtterWiki (`wiki.home`) (5 tools)

| Tool | Role |
| :--- | :--- |
| `wiki_read.py` | List or read a specific Markdown page |
| `wiki_search.py` | Read-only keyword search across `.md` pages on sandbox; returns snippets only |
| `wiki_write.py` | Create/update a page and commit it to Git |
| `wiki_manage.py` | Move/rename/delete pages, or trigger a Qdrant re-index after refactoring |
| `curate_wiki.py` | Regenerate wiki pages from Git using agx-orin, with `force` and `prune` controls |

### 4. Knowledge, Memory & RAG (4 tools)

| Tool | Role |
| :--- | :--- |
| `rag_search.py` | Semantic vector search over homelab-iac playbooks/docs and OtterWiki, stored in Qdrant on orin-nano |
| `sync_rag.py` | Rebuild or incrementally update that Qdrant index from canonical Git files, skipping unchanged files |
| `remember_fact.py` | Stage a behavioral inference into `profile_user.yaml` for operator approval |
| `save_skill.py` | Append a validated multi-step runbook to `SKILLS.md` |

`sync_rag.py` and `wiki_manage.py` (action `reindex`) are the two paths that refresh the vector store consumed by `rag_search.py`.

### 5. External & Multimodal Retrieval (3 tools)

| Tool | Role |
| :--- | :--- |
| `web_search.py` | Public web search for docs, releases, troubleshooting |
| `fetch_url.py` | Fetch readable plain text from a specific http/https URL |
| `vision_analyze.py` | Image/screenshot/diagram analysis via Qwen2.5-VL-7B on agx-orin |

### 6. Gated / Approval-Required Actions (2 tools)

These mutate state or extend the toolchain and are explicitly conditioned on operator intent.

| Tool | Gate |
| :--- | :--- |
| `create_tool.py` | "ONLY call when the user explicitly asks to create, build, or make a new tool" — drafts a read-only tool and stages it for approval |
| `restart_service.py` | Allowlisted service only (`raphael-web`); requires `confirmed: true` and prior operator confirmation |

`remember_fact.py` and `save_skill.py` are also approval-gated in effect: both stage content into `profile_user.yaml` / `SKILLS.md` rather than applying it silently.

### 7. Undocumented (1 tool)

`stage_netboot.py` — registered, `run(**kwargs)`, no catalog description.

---

## Tier Routing Notes (`router_triage.py`)

`router_triage.py` classifies every incoming prompt into exactly one tier word — **CHAT**, **CODE**, or **STRATEGY** — and returns only that word. The classification runs through a strict precedence chain.

### Step 1 — Explicit tier mentions (short-circuit)

| Condition in prompt (lowercased) | Tier |
| :--- | :--- |
| `@router` or `@3b` | `CHAT` |
| `@14b` or `@tactician` | `CODE` |
| `@32b`, `@35b`, `@strategist`, `@think`, **or** prompt length ≥ 601 characters | `STRATEGY` |

The 601-character rule is a hard length override: a long prompt is assumed to be strategic regardless of wording.

### Step 2 — Strategy keyword triggers

If no mention matched, the prompt is checked against `strat_triggers`:

`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`

Any hit → `STRATEGY`. This is the tier that matches `scout_and_surgery.py` (multi-file surgery) and Ansible/playbook work in `homelab-iac`.

### Step 3 — Tool keyword triggers

If no strategy trigger fired, the prompt is checked against `tool_triggers`:

`status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `discover`, `service`, `node`, `gpu`, `display`, `result`, `detail`, `show`, `output`, `list`

Any hit → `CODE`. These map directly onto the observability and knowledge groups above — e.g. `health`/`temp`/`uptime`/`inventory`/`node`/`gpu` for the cluster tools, `discover` for `discover_nodes.py`, `search`/`rag`/`wiki` for the RAG and OtterWiki tools, `restart`/`service` for `restart_service.py`, and `git` for `git_sync.py`.

### Step 4 — 3B classifier fallback

Only if steps 1–3 all miss does the router make a network call:

- **Endpoint:** `{ROUTER_URL}/chat/completions` (from `config.ROUTER_URL`), `POST`, `Content-Type: application/json`
- **Model:** `qwen2.5-3b-instruct`
- **Payload:** the `TRIAGE_SYSTEM` system prompt plus the user prompt **truncated to the first 500 characters**
- **Decoding:** `max_tokens: 6`, `temperature: 0.0`
- **Timeout:** 2.5 seconds
- **Parsing:** the response content is uppercased and scanned in the order `CHAT`, `CODE`, `STRATEGY`; the first tier word found in the text wins

### Step 5 — Hard failure default

If the 3B call raises or times out, the exception is swallowed and the `strat_triggers` tuple is re-checked locally: `STRATEGY` on a match, otherwise **`CODE`**. `CODE` is therefore the safest default tier in the system.

### Tier semantics (from `TRIAGE_SYSTEM`)

| Tier | Definition |
| :--- | :--- |
| `CHAT` | Greetings, thanks, acknowledgments, simple conversational replies — no tools, no multi-step planning |
| `CODE` | Single-file scripts, shell commands, syntax fixes, git/file operations |
| `STRATEGY` | Architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis, system planning |

Note that **no tool in the registry is CHAT-tier by design** — CHAT is reserved for conversational replies that invoke nothing. Every tool listed above is reachable through the `CODE` tier via the `tool_triggers` list, with the heavier multi-model work (`scout_and_surgery.py`, `curate_wiki.py`) naturally landing in `STRATEGY`.

---
*Auto-curated by Raphael (`agx-orin`) from Git on 2026-12-06 07:38 UTC.*
