# 3-Tier llama-server Inference Backends

## 1. Purpose & Architecture

The homelab employs a **three-tier inference pipeline** built on `llama-server` (llama.cpp's OpenAI-compatible HTTP server). Each tier is tailored to a specific hardware class and reasoning depth, ensuring efficient resource utilization. This setup allows for low-latency responses to simple queries while reserving powerful hardware for complex tasks.

| Tier | Role | Host | Model |
|------|------|------|-------|
| Tier-0 | Router / Triage | `orin-nano` (`192.168.1.116`) | Qwen2.5-3B-Instruct |
| Tier-1 | Fast Tactician | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Qwen2.5-Coder-7B |
| Tier-2 | Deep Strategist | `agx-orin` (`192.168.1.128`) | Qwen4-35B-A3B-UD-IQ4_XS |

### Triage Router (`router_triage.py`)

The lightweight triage router (`router_triage.py`) classifies incoming prompts into one of three categories: `CHAT`, `CODE`, or `STRATEGY`. This classification is based on keyword heuristics and a fallback call to a fast 3B model. The result directs the request to the appropriate backend.

**Request flow:**

1. User prompt arrives at the router (port `8085` on `orin-nano`).
2. `classify_tier()` inspects the prompt for explicit `@`-mentions (`@router`, `@14b`, `@32b`), keyword triggers, and word count.
3. Ambiguous prompts are sent to the 3B model with a strict system prompt that demands a single-word answer.
4. The result (`CHAT` → Tier-0, `CODE` → Tier-1, `STRATEGY` → Tier-2) is returned to the caller, which then forwards the full request to the appropriate `llama-server` endpoint.

This design ensures that simple queries are handled efficiently while complex tasks are reserved for powerful hardware.

## 2. Configuration & Components

### Tier-0: Router / Triage (`orin-nano`)

| Setting | Value |
|---------|-------|
| Hardware | NVIDIA Jetson Orin Nano |
| Model | Qwen2.5-3B-Instruct |

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

| Setting | Value |
|---------|-------|
| Hardware | Intel Z170N Gaming-5 |
| Model | Qwen2.5-Coder-7B |

### Tier-2: Deep Strategist (`agx-orin`)

| Setting | Value |
|---------|-------|
| Hardware | NVIDIA Jetson AGX Orin |
| Model | Qwen4-35B-A3B-UD-IQ4_XS |

### Configuration Files

#### `config.py`

```python
import os
from pathlib import Path
from dotenv import load_dotenv

BASE_DIR = Path(__file__).resolve().parent
load_dotenv(BASE_DIR / ".env")

LLM_HOST = os.getenv("LLM_HOST", "127.0.0.1")
LLM_PORT = int(os.getenv("LLM_PORT", "8080"))
API_URL = f"http://{LLM_HOST}:{LLM_PORT}/" + "v1"
MODEL = os.getenv("LLM_MODEL", "qwen2.5-coder-14b")

# Actual model identifiers reported by each inference server.
ORIN_NANO_MODEL = os.getenv(
    "ORIN_NANO_MODEL",
    "/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf"
)
Z170N_MODEL = os.getenv("Z170N_MODEL", "qwen2.5-coder-7b")
ORIN_MODEL = os.getenv(
    "ORIN_MODEL",
    "/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf"
)

ORIN_HOST = os.getenv("ORIN_HOST", "192.168.1.128")
ORIN_NANO_HOST = os.getenv("ORIN_NANO_HOST", "192.168.1.116")

ROUTER_URL = os.getenv("ROUTER_URL", f"http://{ORIN_NANO_HOST}:8085/v1")
ORIN_LLM_URL = os.getenv("ORIN_LLM_URL", f"http://{ORIN_HOST}:8080/v1")
VISION_URL = os.getenv("VISION_URL", f"http://{ORIN_HOST}:8082/v1/chat/completions")

STT_URL = os.getenv("STT_URL", f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions")
TTS_URL = os.getenv("TTS_URL", f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech")
RAG_URL = os.getenv("RAG_URL", f"http://{ORIN_HOST}:8002")

SSH_USER = os.getenv("SSH_USER", os.getenv("USER", "ubuntu"))
SSH_KEY_PATH = <redacted>

PXE_HOST = os.getenv("PXE_HOST", "127.0.0.1")
PXE_HTTP_PORT = int(os.getenv("PXE_HTTP_PORT", "8081"))

MAPPER_URL = os.getenv("MAPPER_URL", f"http://{ORIN_NANO_HOST}:8003")
Z170N_LLM_URL = os.getenv("Z170N_LLM_URL", "http://192.168.1." + "103:8080/v1")

WIKI
... [truncated]
```

#### `router_triage.py`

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

    tool_triggers = ("hardware", "ram", "dimm", "motherboard", "spec", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "
... [truncated]
```

#### `profile_infra.yaml`

```yaml
schema_version

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:30 AM EST.*
