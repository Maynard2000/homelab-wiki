# Raphael Tool Registry

This page is the authoritative index of every tool registered in the Raphael `lab-runner` toolset, followed by functional groupings and the tier-routing logic that decides which model tier handles a given request.

**Total registered tools: 26**

## Complete Tool Catalog

| Tool File | `TOOL_NAME` | `run()` Signature | Description |
| :--- | :--- | :--- | :--- |
| `audit_node.py` | `audit_node` | `run(hostname)` | Runs a safe read-only baseline and disk audit on a target node from inventory.json (checks OS/packages/services on Alpine, or partition layout, top disk consumers, and Docker df on Debian/Ubuntu). Args: {hostname} |
| `check_docker.py` | `check_docker` | `run()` | Checks the status of Docker service and lists running containers on all cluster nodes. Args: {} |
| `cluster_health.py` | `cluster_health` | `run()` | Run a fast, role-aware health check across all cluster nodes in inventory.json. |
| `cluster_temps.py` | `cluster_temps` | `run()` | Report CPU and GPU temperatures in Celsius across all discovered cluster nodes in inventory.json. |
| `cluster_uptime.py` | `cluster_uptime` | `run()` | Reports uptime and 1-minute load average across all nodes in inventory.json. |
| `create_tool.py` | `create_tool` | `run(tool_name, spec)` | ONLY call when the user explicitly asks to create, build, or make a new tool. Drafts a read-only homelab tool and stages it for approval. Args: {"tool_name": "<snake_case_name>", "spec": "<what the tool should do>"}. |
| `curate_wiki.py` | `curate_wiki` | `run(action, section)` | Inspect OtterWiki (wiki.home) sections against current Git state (homelab-iac & lab-runner) and align them. Args: {"action": "audit\|align\|prune", "section": "<01-architecture\|02-cluster-nodes\|03-data-flows\|04-tool-registry\|05-runbooks-and-roadmap\|all>"}. |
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

> **Note:** `stage_netboot.py` is registered with a `run(**kwargs)` signature but carries no description in the extracted catalog. Treat it as undocumented until its docstring is filled in.

## Functional Groupings

Each tool is assigned to exactly one primary group below so the 26 entries reconcile against the catalog.

### 1. Cluster & Node Introspection (7)

Read-only observation of the machines described in `inventory.json`.

| Tool | Purpose |
| :--- | :--- |
| `discover_nodes` | LAN scan; detects OS, init system, hardware, RAM, GPU, Docker status; writes `inventory.json` and `inventory.md` |
| `read_inventory` | Lists known machines, IPs, OS, hardware, RAM, GPUs |
| `cluster_health` | Fast role-aware health check across all nodes |
| `cluster_uptime` | Uptime and 1-minute load average across all nodes |
| `cluster_temps` | CPU and GPU temperatures in Celsius across all nodes |
| `check_docker` | Docker service status and running containers on all nodes |
| `audit_node` | Per-host baseline and disk audit; Alpine path checks OS/packages/services, Debian/Ubuntu path checks partition layout, top disk consumers, and Docker `df` |

### 2. Repository Inspection & Code Surgery (4)

| Tool | Purpose |
| :--- | :--- |
| `repo_map` | Full file list, Python AST functions/routes, web contracts, YAML/JSON config keys for `lab-runner` or `homelab-iac` |
| `read_file` | Reads text/Markdown/YAML/Python files under `~/lab-runner` or `~/homelab-iac` |
| `scout_and_surgery` | Multi-model pipeline: orin-nano AST mapper → z170n (14B) line-range scouting → agx-orin (32B) patch drafting → staged unified diff |
| `git_sync` | Stage, commit, and push in the allowed repos `raphael` or `homelab-iac` |

### 3. Knowledge Base & Memory (3)

| Tool | Purpose |
| :--- | :--- |
| `rag_search` | Semantic vector search over homelab-iac playbooks/docs and OtterWiki, backed by Qdrant on orin-nano |
| `sync_rag` | Rebuild or incrementally update that Qdrant index from canonical Git files, skipping unchanged files |
| `remember_fact` | Stage a behavioral inference or preference into `profile_user.yaml` for operator approval |

### 4. OtterWiki (`wiki.home`) (5)

| Tool | Purpose |
| :--- | :--- |
| `wiki_read` | List or read Markdown pages |
| `wiki_search` | Read-only keyword search returning snippets only |
| `wiki_write` | Create/update a page and commit it to Git |
| `wiki_manage` | Move/rename/delete pages, or trigger a Qdrant re-index after refactoring |
| `curate_wiki` | Inspect OtterWiki sections against current Git state (`homelab-iac` & `lab-runner`) and align them; `action` is `audit`, `align`, or `prune`, and `section` selects `01-architecture`, `02-cluster-nodes`, `03-data-flows`, `04-tool-registry`, `05-runbooks-and-roadmap`, or `all` |

### 5. External Web Access (2)

| Tool | Purpose |
| :--- | :--- |
| `web_search` | Public web search for documentation, releases, troubleshooting |
| `fetch_url` | Fetch and extract readable plain text from a specific http/https URL |

### 6. Service Operations (1)

| Tool | Purpose |
| :--- | :--- |
| `restart_service` | Restarts the allowlisted service `raphael-web` after patches; requires `confirmed: true` and prior operator confirmation |

### 7. Self-Extension & Runbook Capture (2)

| Tool | Purpose |
| :--- | :--- |
| `create_tool` | Drafts a read-only homelab tool and stages it for approval — only on explicit user request |
| `save_skill` | Appends a validated multi-step runbook to `SKILLS.md` — only on explicit user request |

### 8. Vision (1)

| Tool | Purpose |
| :--- | :--- |
| `vision_analyze` | Analyzes a local image, terminal screenshot, or technical diagram using Qwen2.5-VL-7B on agx-orin |

### 9. Provisioning (1)

| Tool | Purpose |
| :--- | :--- |
| `stage_netboot` | Registered, signature `run(**kwargs)`, no catalog description |

## Tier Routing Notes (`router_triage.py`)

`router_triage.py` classifies every prompt into exactly one of three tier words — **CHAT**, **CODE**, or **STRATEGY** — before any tool selection happens. The `TRIAGE_SYSTEM` prompt defines them as:

- **CHAT** — greetings, thanks, acknowledgments, simple conversational replies, no tools or multi-step planning.
- **CODE** — single-file scripts, shell commands, syntax fixes, git/file operations.
- **STRATEGY** — architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis, system planning.

The system prompt closes with the instruction: *"Reply with ONLY one word: CHAT, CODE, or STRATEGY."*

### Resolution Order

`classify_tier(prompt)` strips the prompt, lowercases it into `low`, and evaluates rules in strict order, returning on the first match:

1. **Explicit tier aliases** (checked against the lowercased prompt):
   - `@router` or `@3b` → `CHAT`
   - `@14b` or `@tactician` → `CODE`
   - `@32b`, `@35b`, `@strategist`, `@think` → `STRATEGY`
2. **Prompt length override** — `len(p) >= 601` also returns `STRATEGY`. This check lives in the *same* `if` statement as the 32B aliases above, so it is evaluated at that same point in the order, not as a later pass.
3. **Strategy keyword triggers** — any of: `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd` → `STRATEGY`.
4. **Tool keyword triggers** — any of: `status`, `health`, `scan`, `check`, `temp`, `uptime`, `inventory`, `search`, `rag`, `wiki`, `log`, `restart`, `deploy`, `git`, `discover`, `service`, `node`, `gpu`, `display`, `result`, `detail`, `show`, `output`, `list` → `CODE`.
5. **Small-model LLM triage** — if no keyword matched, the prompt is POSTed as JSON to `{ROUTER_URL}/chat/completions` (`ROUTER_URL` imported from `config.py`) with `Content-Type: application/json`, using model `qwen2.5-3b-instruct`, the `TRIAGE_SYSTEM` text as the system message, the user prompt truncated to its first 500 characters (`p[:500]`), `max_tokens: 6`, and `temperature: 0.0`. The call uses a 2.5-second timeout. The returned `choices[0].message.content` is stripped, uppercased, and scanned for the first of `CHAT`, `CODE`, `STRATEGY` found in it.
6. **Fallback** — reached if the triage call raises for any reason (the `except` block simply `pass`es) *or* if the 3B model responds with text containing none of the three tier words. The strategy trigger list is re-checked; a match returns `STRATEGY`, otherwise the default is `CODE`.

### How the Trigger Lists Map to the Tool Registry

The `tool_triggers` list is effectively a vocabulary index over the read-only tools in groups 1–5 above:

| Trigger word(s) | Tools it typically selects |
| :--- | :--- |
| `status`, `check`, `service` | `check_docker`, `audit_node`, `restart_service` |
| `health` | `cluster_health` |
| `uptime` | `cluster_uptime` |
| `temp`, `gpu` | `cluster_temps`, `read_inventory`, `discover_nodes` |
| `inventory`, `node`, `scan`, `discover` | `read_inventory`, `discover_nodes`, `audit_node`, `cluster_*` |
| `search`, `rag` | `rag_search`, `wiki_search`, `web_search`, `sync_rag` |
| `wiki` | `wiki_read`, `wiki_search`, `wiki_write`, `wiki_manage`, `curate_wiki` |
| `git` | `git_sync` |
| `restart`, `deploy` | `restart_service` |
| `log`, `display`, `result`, `detail`, `show`, `output`, `list` | Generic result-display phrasing rather than a specific tool |

Two consequences worth remembering:

- **`tool_triggers` never routes to STRATEGY.** Any prompt containing a tool keyword is capped at the `CODE` tier unless a strategy trigger or an explicit alias fires first — and strategy triggers are evaluated *before* tool triggers, so a prompt like "refactor the health check" resolves to `STRATEGY`, not `CODE`.
- **The default is CODE, not CHAT.** Both the LLM-triage failure path and the no-keyword fallback land on `CODE`. `CHAT` is only reachable via an explicit `@router`/`@3b` alias or a successful 3B classifier response, which is why conversational prompts that happen to contain words like "show" or "list" get escalated into tool-capable tiers.

---
*Auto-curated by Raphael (`agx-orin`) from Git on 2026-12-06 07:41 UTC.*

---
*Auto-curated by Raphael (`agx-orin`) from Git on 2026-12-06 08:07 UTC.*
