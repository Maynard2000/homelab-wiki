# Cluster Nodes, Hardware & Live Service Behaviors

*Auto-curated by Raphael (`agx-orin`) from Git on 2026-12-06 07:41 UTC.*

This page is the authoritative map of **what exists in the cluster, what the hardware is, and what is actually running**. It is written strictly from three sources of truth in `~/homelab-iac`:

1. `profile_infra.yaml` — the declarative node/service profile (intent vs. observed reality).
2. `config.py` — the client-side endpoint registry the Raphael runner uses to reach services.
3. The Ansible playbooks — the concrete systemd units, ports, models, and directories that get deployed.

---

## 1. How the Profile Models Reality

`profile_infra.yaml` declares:

| Key | Value |
|---|---|
| `schema_version` | `1.0` |
| `inventory_source` | `~/homelab-iac/inventory.json` |
| `iac_repo` | `~/homelab-iac` |
| `inventory_snapshot` | `2026-12-03T13:50:21Z` |

Every node and service is described in **three parallel state lanes**, which is the single most important concept on this page:

| Lane | Meaning (verbatim from the profile) |
|---|---|
| `defined` | Operator-authored intent; authoritative. |
| `detected` | Machine-observed reality; read-only, refreshed by discovery. |
| `future` | Planned work; excluded from drift calculations. |

Practical consequence: **`defined` tells you what you asked for; `detected` tells you what is answering on the wire right now.** When they disagree, the disagreement is the drift. When `future` disagrees, it is a roadmap item, not a fault.

---

## 2. Cluster Node Roster

Three nodes are registered (`registered: true` on all three). Endpoint addresses, SSH ports, and FQDNs are **not hardcoded** in the profile — they are interpolated from the inventory at render time (`${INVENTORY.<node>.ip}`, `${INVENTORY.<node>.ssh_port}`, `${INVENTORY.<node>.fqdn}`). The concrete IPs below come from `config.py` defaults and playbook vars, not from the profile.

| Node | Roles (defined = detected) | Future roles | Primary LLM port | Loaded model (detected) |
|---|---|---|---|---|
| `agx-orin` | `tier-2-deep-strategist`, `edge-ai-worker` | `vision-inference`, `ml-offload` | `8080` | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `maynard-Z170N-Gaming-5` | `tier-1-fast-tactician`, `bare-metal-inference` | `code-scout` | `8080` | `qwen2.5-coder-14b` |
| `orin-nano` | `sensory-hub`, `memory-rag-host` | `tier-0-fast-triage-router` | `8085` (router) | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |

### 2.1 `agx-orin` — Tier-2 Deep Strategist

**Hardware (as declared in the profile):**

| Field | Value |
|---|---|
| `model` | NVIDIA Jetson AGX Orin Developer Kit |
| `arch` | `aarch64` |
| `soc` | NVIDIA Jetson AGX Orin |
| `memory_gb` | `${INVENTORY.agx-orin.ram_gb}` (inventory-resolved) |
| `accelerator` | Orin (nvgpu) |
| `os` / `init` / `docker` | inventory-resolved |

**Baseline configuration** (`setup-agx-orin.yml`) pins the network and power envelope:

- Static IPv4 `192.168.1.128/24` on NetworkManager connection `Wired connection 1`, interface `eno1`.
- Gateway `192.168.1.1`; DNS `192.168.1.2 1.1.1.1`.
- Passwordless sudo via `/etc/sudoers.d/maynard` (`maynard ALL=(ALL) NOPASSWD:ALL`, mode `0440`, validated with `visudo -cf %s`).
- `/etc/profile.d/cuda.sh` exports `/usr/local/cuda/bin` on `PATH` and `/usr/local/cuda/lib64` on `LD_LIBRARY_PATH`.
- `nvpmodel -m 0` sets **MAXN** power mode.
- `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`, `WantedBy=multi-user.target`) runs `/usr/bin/jetson_clocks` at boot to lock clocks at maximum.
- Docker is enabled and started.

**Live service:** `llama-server.service` on port `8080`, `state: enabled` (defined) and `state: running` (detected).

The unit that is actually in effect is the one written by `deploy-agx-llamacpp-qwen4.yml`:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B)
After=network-online.target jetson-clocks.service
Wants=network-online.target

[Service]
Type=simple
User=maynard
Group=maynard
WorkingDirectory=/opt/llama.cpp
Environment="PATH=/usr/local/cuda/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
Environment="LD_LIBRARY_PATH=/usr/local/cuda/lib64"
ExecStart=/opt/llama.cpp/build/bin/llama-server \
  -m /opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf \
  --host 0.0.0.0 --port 8080 \
  -ngl 99 -c 32768 -ctk q8_0 -ctv q8_0 -fa on \
  --load-mode mmap --lazy-mode on \
  -ot per_layer_token_embd=CPU \
  --spec-type draft-mtp --spec-draft-n-max 2 \
  --parallel 1 --slots --metrics
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Reading the flags: `-ngl 99` offloads every layer to the Orin GPU; `-c 32768` is the context window; `-ctk q8_0 -ctv q8_0` quantizes the attention key/cache tensors to 8-bit to save unified memory; `-fa on` enables flash attention; `--load-mode mmap --lazy-mode on` maps the GGUF rather than fully resident-loading it; `-ot per_layer_token_embd=CPU` keeps the token-embedding tensor on CPU; `--spec-type draft-mtp --spec-draft-n-max 2` enables multi-token-prediction speculative decoding with two draft tokens; `--slots --metrics` exposes per-slot state and Prometheus-style metrics.

> **Superseded unit warning.** `deploy-orin-llm.yml` also writes to the *same* path, `/etc/systemd/system/llama-server.service`, but for a different model: `Qwen2.5-32B-Instruct-Q4_K_M.gguf` (from `bartowski/Qwen2.5-32B-Instruct-GGUF`, ~19.8 GB) with `-c 24576`. Because the profile's `detected` lane reports `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` loaded on `:8080`, the **Qwen4-35B unit is the live configuration**; the 32B unit is historical. Re-running `deploy-orin-llm.yml` would overwrite the active unit file and swap the served model.

That 32B playbook also provisions a **16 GB NVMe swapfile** for unified-memory headroom: `fallocate -l 16384M /swap

---
*Auto-curated by Raphael (`agx-orin`) from Git on 2026-12-06 08:02 UTC.*
