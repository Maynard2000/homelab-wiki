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
| LLM_HOST | `127.0.0.1` |
| LLM_PORT | `8080` |
| MODEL | `qwen2.5-coder-14b` |
| ORIN_NANO_MODEL | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| ORIN_HOST | `192.168.1.128` |
| ORIN_NANO_HOST | `192.168.1.116` |
| ROUTER_URL | `http://192.168.1.116:8085/v1` |
| ORIN_LLM_URL | `http://192.168.1.128:8080/v1` |
| SSH_USER | `ubuntu` |
| SSH_KEY_PATH | `<redacted>` |
| PXE_HOST | `127.0.0.1` |
| PXE_HTTP_PORT | `8081` |
| MAPPER_URL | `http://192.168.1.116:8003` |
| Z170N_LLM_URL | `http://192.168.1.103:8080/v1` |

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

| Setting | Value |
|---------|-------|
| LLM_HOST | `127.0.0.1` |
| LLM_PORT | `8080` |
| MODEL | `qwen2.5-coder-7b` |
| ORIN_NANO_MODEL | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| ORIN_HOST | `192.168.1.128` |
| ORIN_NANO_HOST | `192.168.1.116` |
| ROUTER_URL | `http://192.168.1.116:8085/v1` |
| ORIN_LLM_URL | `http://192.168.1.128:8080/v1` |
| SSH_USER | `ubuntu` |
| SSH_KEY_PATH | `<redacted>` |
| PXE_HOST | `127.0.0.1` |
| PXE_HTTP_PORT | `8081` |
| MAPPER_URL | `http://192.168.1.116:8003` |
| Z170N_LLM_URL | `http://192.168.1.103:8080/v1` |

### Tier-2: Deep Strategist (`agx-orin`)

| Setting | Value |
|---------|-------|
| LLM_HOST | `127.0.0.1` |
| LLM_PORT | `8080` |
| MODEL | `qwen2.5-coder-14b` |
| ORIN_NANO_MODEL | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| ORIN_HOST | `192.168.1.128` |
| ORIN_NANO_HOST | `192.168.1.116` |
| ROUTER_URL | `http://192.168.1.116:8085/v1` |
| ORIN_LLM_URL | `http://192.168.1.128:8080/v1` |
| SSH_USER | `ubuntu` |
| SSH_KEY_PATH | `<redacted>` |
| PXE_HOST | `127.0.0.1` |
| PXE_HTTP_PORT | `8081` |
| MAPPER_URL | `http://192.168.1.116:8003` |
| Z170N_LLM_URL | `http://192.168.1.103:8080/v1` |

## 3. Deployment/wiring (ports, systemd, playbooks)

### Ports

| Tier | Service | Port |
|------|---------|------|
| Tier-0 | llama-server | `8080` |
| Tier-1 | llama-server | `8080` |
| Tier-2 | llama-server | `8080` |
| Tier-0 | router_triage.py | `8085` |

### systemd

| Service | Unit File | Host |
|---------|-----------|------|
| llama-server | `llama-server.service` | `orin-nano`, `maynard-Z170N-Gaming-5`, `agx-orin` |
| router_triage.py | `router_triage.service` | `orin-nano` |

### Playbooks

| Playbook | Role | Host |
|----------|------|------|
| `deploy_llama_server.yml` | Deploy llama-server | `orin-nano`, `maynard-Z170N-Gaming-5`, `agx-orin` |
| `deploy_router_triage.yml` | Deploy router_triage.py | `orin-nano` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **llama-server**: An OpenAI-compatible HTTP server for running language models.
- **Qwen2.5-3B-Instruct**: A 3B parameter language model designed for instruction-following.
- **Qwen2.5-Coder-7B**: A 7B parameter language model optimized for coding tasks.
- **Qwen4-35B-A3B-UD-IQ4

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:09 AM EST.*
