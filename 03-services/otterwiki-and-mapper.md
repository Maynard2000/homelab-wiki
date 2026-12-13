# OtterWiki & AST Repo Mapper

## Purpose & Architecture

OtterWiki and `raphael-mapper` are integral components of the homelab's infrastructure, designed to enhance documentation and code intelligence. OtterWiki serves as a human-readable documentation hub accessible at `http://wiki.home`, while `raphael-mapper` is a stateless FastAPI microservice that parses source repositories into Abstract Syntax Trees (AST), Web Contract Maps, and Config Key Maps on-the-fly.

OtterWiki provides a version-controlled Markdown wiki that Raphael curates automatically. Pages are committed to a Git repository (`WIKI_REPO`) and served via OtterWiki's built-in web server. The `curate_wiki` tool discovers new subjects from Git diffs and RAG hits, synthesizes content using an LLM, and publishes pages via `wiki_write` over SSH.

`raphael-mapper` enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files. It parses Python source via the stdlib `ast` module, producing structured representations of imports, classes, functions, and call graphs. This dramatically reduces context-window consumption during code analysis tasks.

Both services run on `orin-nano` and are managed via Ansible playbooks with systemd units for automatic restart and boot-time activation.

## Configuration & Components

### Service Inventory

| Service | Host (`IP`) | Port | Unit |
|---------|-------------|------|------|
| OtterWiki | `orin-nano` (`192.168.1.116`) | `8080` | `otterwiki.service` |
| Raphael Mapper | `orin-nano` (`192.168.1.116`) | `8003` | `raphael-mapper.service` |

### OtterWiki Components

- **Web Interface:** Serves Markdown pages at `http://wiki.home` on port `8080`
- **Git Backend:** Pages stored in a Git repository (`WIKI_REPO`), c

## RAG Knowledge Hits

## Canonical Git Files

### wiki_write.py
```python
import base64
import shlex
from ._wiki_guard import WIKI_REPO, lint_markdown, lint_wiki_path, normalize_args, run_wiki_ssh, tool_err

TOOL_NAME = "wiki_write"
TOOL_DESC = 'Create or update a Markdown page in http://wiki.home and commit it to Git. Args: {"page": "<relative_path.md>", "content": "<markdown_text>"}.'

def run(page: str = "", content: str = "", **kwargs) -> str:
    parsed = normalize_args(
        {"page": page, "content": content, **kwargs},
        {"page": ("page", "path", "slug", "file"), "content": ("content", "body", "markdown", "text")},
    )
    clean_page = lint_wiki_path(parsed["page"], allow_spaces=False)
    if not clean_page:
        return tool_err(TOOL_NAME, f"Valid 'page' path is required (extra keys received: {parsed['_extra_keys']}).")

    clean_body, md_err = lint_markdown(parsed["content"], min_chars=10)
    if md_err:
        return tool_err(TOOL_NAME, f"{md_err} Fix 'content' and retry.")

    b64 = base64.b64encode(clean_body.encode("utf-8") + b"\n").decode("ascii")
    q_page = shlex.quote(clean_page)
    remote_cmd = (
        f"mkdir -p {WIKI_REPO}/$(dirname {q_page}) && "
        f"echo {shlex.quote(b64)} | base64 -d > {WIKI_REPO}/{q_page} && "
        f"cd {WIKI_REPO} && "
        f"git config user.name 'Raphael' && git config user.email 'raphael@homelab.local' && "
        f"git add {q_page} && "
        f"(git diff --cached --quiet || git commit -m {shlex.quote(f'Raphael: update {clean_page}')})"
    )

    ok, out = run_wiki_ssh(TOOL_NAME, remote_cmd, timeout=15)
    if not ok:
        return out
    return f"Published {clean_page}"
```

### curate_wiki.py
```python
import json
import subprocess
import sys
import threading
import time
from datetime import datetime
from zoneinfo import ZoneInfo
from pathlib import Path
from config import SSH_KEY_PATH, SSH_USER, WIKI_HOST
from ._wiki_architect import load_manifest, optimize_taxonomy
from ._wiki_planner import IAC_DIR, RUNNER_DIR, git_changed_files, git_head, synthesize_subject
from .wiki_manage import WIKI_REPO, run as wiki_manage_run
from .wiki_read import run as wiki_read_run
from .wiki_write import run as wiki_write_run

TOOL_NAME = "curate_wiki"
TOOL_DESC = (
    "Discover new wiki subjects from Git/RAG, curate pages with TLA/concept learning sections, or inspect/reorganize wiki topology. "
    'Args: {"action": "curate|status|step|reorganize|pause|resume|prune", "subject": "<optional slug>"}.'
)

STATE_FILE = Path.home() / ".cache" / "raphael_wiki_state.json"
_WORK_LOCK = threading.Lock()
_LAST_USER_ACTIVE = 0.0
_DAEMON_STARTED = False

def _load_state() -> dict:
    if STATE_FILE.exists():
        try:
            return json.loads(STATE_FILE.read_text(encoding="utf-8"))
        except Exception as exc:
            s_err = {"paused": False, "iac_sha": "", "runner_sha": "", "pending_files": [], "last_curated": {}, "cursor": 0, "tracks": [], "last_error": f"load_state: {type(exc).__name__}: {exc}"}
            _save_state(s_err)
            return s_err
    return {"paused": False, "iac_sha": "", "runner_sha": "", "pending_files": [], "last_curated": {}, "cursor": 0, "tracks": []}

def _save_state(st: dict) -> None:
    STATE_FILE.parent.mkdir(parents=True, exist_ok=True)
    STATE_FILE.write_text(json.dumps(st, indent=2), encoding="utf-8")

def run(action: str = "curate", subject: str = "") -> str:
    with _WORK_LOCK:
        state = _load_state()
        if action == "curate":
            if state["paused"]:
                return "Curator is paused. Use 'resume' to continue."
            files = git_changed_files(WIKI_REPO, state["last_curated"].get(subject, ""))
            for file in files:
                synthesize_subject(file, state)
            state["last_curated"][subject] = git_head(WIKI_REPO)
            _save_state(state)
            return f"Curated {len(files)} files."
        elif action == "status":
            return json.dumps(state, indent=2)
        # Add more actions as needed
        else:
            return f"Unknown action: {action}"
```

### _wiki_planner.py
```python
import re
import ast
import json
import subprocess
import urllib.request
from pathlib import Path
import yaml
from config import ORIN_LLM_URL, RAG_URL, Z170N_LLM_URL

IAC_DIR = Path.home() / "homelab-iac"
RUNNER_DIR = Path.home() / "lab-runner"
SCAN_ROOTS = [Path.home(), Path.home() / "projects"]

def _pick_llm_url() -> tuple[str, str]:
    for url, label in ((ORIN_LLM_URL, "agx-orin"), (Z170N_LLM_URL, "z170n")):
        try:
            urllib.request.urlopen(url.replace("/v1", "/health"), timeout=0.6)
            return url, label
        except Exception:
            continue
    return ORIN_LLM_URL, "agx-orin"

def read_safe(path: Path, max_chars: int = 4500) -> str:
    if not path.exists() or not path.is_file():
        return ""
    from ._exec import redact_text
    text

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:07 AM EST.*
