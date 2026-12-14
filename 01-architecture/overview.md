# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab employs a **3-tier asymmetric inference architecture** to efficiently distribute AI inference tasks across different hardware resources. This architecture ensures that each tier is specialized based on its hardware capabilities, thereby optimizing performance and resource utilization. The core design principle is **VRAM isolation**, where each tier runs a model sized to its hardware's memory envelope, and a **control plane** (the `lab-runner`) routes requests to the appropriate tier based on task complexity.

| Tier | Role | Model | Hardware |
|------|------|-------|----------|
| Tier-0 | Fast triage | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.116`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.103`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.128`) |

The architecture is **asymmetric** because no single node can serve all workloads. The Jetson AGX Orin (30 GB unified memory) handles the largest model, the GTX 1080 Ti desktop handles mid-range coding tasks, and the Jetson Orin NX handles lightweight triage and routing. This avoids VRAM contention and allows each node to specialize.

The control plane — `lab-runner` — sits logically on `ai-master` (`192.168.1.102`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector database.

## Configuration & Components

### Inventory Management

The inventory is managed using a JSON file (`inventory.json`) that lists all nodes in the homelab. Each node has details such as hostname, IP, OS, hardware, and resource specifications.

```json
{
  "updated_utc": "2026-12-13T15:21:53Z",
  "nodes": [
    {
      "hostname": "orin-nano",
      "ip": "192.168.1.116",
      "os": "Ubuntu 26.04.1 LTS",
      "init": "systemd",
      "arch": "aarch64",
      "hardware": "NVIDIA Jetson AGX Orin Developer Kit",
      "ram_gb": 30.0,
      "gpu": "Orin (nvgpu)",
      "docker": true,
      "status": "online",
      "last_seen_utc": "2026-12-13T15:21:53Z"
    },
    {
      "hostname": "maynard-Z170N-Gaming-5",
      "ip": "192.168.1.103",
      "os": "Ubuntu 26.04.1 LTS",
      "init": "systemd",
      "arch": "x86_64",
      "hardware": "Intel(R) Core(TM) i7-6700K CPU @ 4.00GHz",
      "ram_gb": 15.1,
      "gpu": "NVIDIA GeForce GTX 1080 Ti",
      "docker": false,
      "status": "online",
      "last_seen_utc": "2026-12-13T15:21:53Z"
    },
    {
      "hostname": "ai-master",
      "ip": "192.168.1.102",
      "os": "Ubuntu 26.04.1 LTS",
      "init": "systemd",
      "arch": "x86_64",
      "hardware": "Intel(R) Core(TM) i5-8500T CPU @ 2.10GHz",
      "ram_gb": 15.0,
      "gpu": "none",
      "docker": true,
      "status": "online",
      "last_seen_utc": "2026-12-13T15:21:53Z"
    }
  ]
}
```

### Configuration Files

The configuration for the homelab is managed using a YAML file (`profile_infra.yaml`). This file defines the roles, services, and hardware specifications for each node.

```yaml
schema_version: '1.0'
inventory_source: ~/homelab-iac/inventory.json
iac_repo: ~/homelab-iac
inventory_snapshot: '2026-12-03T13:50:21Z'
state_semantics:
  defined: Operator-authored intent; authoritative.
  detected: Machine-observed reality; read-only, refreshed by discovery.
  future: Planned work; excluded from drift calculations.
nodes:
  orin-nano:
    registered: false
    endpoint:
      address: ${INVENTORY.orin-nano.ip}
      ssh_port: ${INVENTORY.orin-nano.ssh_port}
      fqdn: ${INVENTORY.orin-nano.fqdn}
    hardware_specs:
      model: NVIDIA Jetson AGX Orin Developer Kit
      arch: aarch64
      soc: NVIDIA Jetson AGX Orin
      memory_gb: ${INVENTORY.orin-nano.ram_gb}
      accelerator: Orin (nvgpu)
      os: ${INVENTORY.orin-nano.os}
      init: ${INVENTORY.orin-nano.init}
      docker: ${INVENTORY.orin-nano.docker}
    roles:
      defined:
      - tier-2-deep-strategist
      - edge-ai-worker
      detected: []
      future:
      - vision-inference
      - ml-offload
    services:
      defined:
      - name: qdrant
        port: '6333'
        unit: qdrant.service
        state: enabled
      - name: raphael-rag
        port: '8002'
        unit: raphael-rag.service
        state: enabled
      - name: llama-server
        port: '8080'
        unit: llama-server.service
        state: enabled
      detected: []
      future:
      - name: vision-model
        port: ${INVENTORY.orin-nano.services.vision.port}
        unit: ${INVENTORY.orin-nano.services.vision.unit}
        state: on-demand
    status:
      defined: active
      detected: unreachable
      future:
```

### Configuration Script

The configuration script (`config.py`) loads environment variables and sets up the configuration for the homelab. This script defines the host, port, and model details for each inference server.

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

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:41 PM EST.*
