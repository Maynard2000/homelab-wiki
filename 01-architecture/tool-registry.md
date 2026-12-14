# Page: Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Wiki & RAG Toolchain (`lab-runner/tools/`)** — A suite of Python modules responsible for wiki page generation, RAG indexing, and tool discovery. These modules feed context back into the routing pipeline so tier-appropriate knowledge is available at execution time.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

## Configuration & Components

### Router Triage Logic

The `classify_tier()` function in `router_triage.py` evaluates prompts through a waterfall of checks:

```python
import json
import urllib.request
from config import ROUTER_URL

TRIAGE_SYSTEM = (
    "Classify the user prompt into exactly one tier word: CHAT, CODE, or STRATEGY.\n"
    "- CHAT: greetings, thanks, acknowledgments, simple conversational replies, no tools or multi-step planning.\n"
    "- CODE: single-file scripts, shell commands, tool lookups, memory/history search, status checks, git/file operations.\n"
    "- STRATEGY: architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis, system planning.\n"
    "Reply with ONLY one word: CHAT, CODE, or STRATEGY."
)


def classify_tier(prompt: str) -> str:
    p = (prompt or "").strip()
    low = p.lower()
    if "@router" in low or "@3b" in low:
        return "CHAT"
    if "@14b" in low or "@tactician" in low:
        return "CODE"
    if "@32b" in low or "@35b" in low or "@strategist" in low or "@think" in low or len(p) >= 601:
        return "STRATEGY"

    strat_triggers = ("architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd")
    if any(t in low for t in strat_triggers):
        return "STRATEGY"

    known_targets = ("ai-master", "z170n", "agx-orin", "orin-nano", "pihole", "sandbox", "appliance", "worker-01", "cluster", "all", ".py", ".yml", ".md", ".json", ".js", ".html")
    if len(low.split()) <= 4 and not any(k in low for k in known_targets):
        return "CHAT"

    tool_triggers = ("hardware", "ram", "dimm", "motherboard", "spec", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "tool", "lookup", "script", "command", "operation", "file", "git", "repository", "branch", "commit", "pull", "push", "merge", "rebase", "diff", "log", "status", "history", "version", "update", "upgrade", "install", "remove", "configure", "setup", "deploy", "run", "execute", "test", "debug", "profile", "monitor", "alert", "log", "trace", "profile", "optimize", "scale", "expand", "contract", "shrink", "resize", "rebuild", "reimage", "reformat", "repartition", "reorganize", "restructure", "rearrange", "realign", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "rebalance", "re

---
*Curated by Raphael from Git + RAG on 2026-12-13 09:18 PM EST.*
