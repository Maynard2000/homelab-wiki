# Raphael AI Homelab Architecture

**Raphael** is a self-hosted, asymmetric, 3-tier AI homelab assistant and Infrastructure-as-Code (IaC) orchestrator modeled after the *Great Sage*. Rather than running a single monolithic LLM on one machine, Raphael separates **control-plane orchestration**, **sensory/memory I/O**, **fast tactical execution**, and **deep architectural reasoning** across dedicated local hardware nodes.

---

## 1. What This Architecture Promotes

* **Zero Memory & Bandwidth Contention:** Heavy reasoning models, fast coding models, and real-time voice/embedding pipelines never compete for the same unified RAM or GPU memory bandwidth.
* **Clean Control Plane (`ai-master`):** The orchestrator runs only lightweight Python/FastAPI routing, tool registries, and state management—never heavy model weights or vector databases.
* **Reproducible Infrastructure as Code (IaC):** All worker services are provisioned declaratively via Ansible playbooks (`~/homelab-iac`) and inspected/committed to Git before execution.
* **Right-Sized Inference Speed vs. Depth:** Everyday queries and tool loops execute at high token rates on dedicated discrete VRAM (`z170n`), while complex planning and multi-file code surgery escalate to a 32B reasoning model (`agx-orin`).
* **Local-First Privacy & Resilience:** Voice transcription, Great Sage DSP speech synthesis, semantic RAG search, and LLM inference run 100% locally on the LAN and over Tailscale HTTPS.

---

## 2. Node Roles & Hardware Topology

| Tier / Role | Hostname | Hardware | Primary Responsibilities & Ports |
| :--- | :--- | :--- | :--- |
| **Control Plane** | `ai-master` | Intel Core i5-8500T, 16 GB RAM | Custom Python + FastAPI/Uvicorn harness (`~/lab-runner/web.py` on `:8090`), tool registry, Spatial Topology SVG, and Ansible execution. |
| **Tier-0: Sensory & Memory Hub** | `orin-nano` | NVIDIA Jetson Orin (16 GB Unified RAM, MAXN, NVMe) | **STT (`:8001`):** `faster-whisper` (`small.en`) with homelab vocabulary prompt.<br>**TTS (`:8880`):** `Kokoro-82M` + fitted Great Sage crystalline stereo DSP.<br>**RAG (`:8002` / `:6333`):** `FastEmbed` (`BAAI/bge-small-en-v1.5`) + `Qdrant` vector DB on NVMe. |
| **Tier-1: Fast Tactician** | `z170n` (`maynard-Z170N-Gaming-5`) | Intel i7-6700K, NVIDIA GTX 1080 Ti (11 GB VRAM, ~484 GB/s) | **`Qwen2.5-Coder-14B-Instruct` (`:8080`):** `llama-server` (`24,576` ctx, `q8_0` KV cache) for rapid coding, tool-calling loops, log compression, and scouting code slices. |
| **Tier-2: Deep Strategist** | `agx-orin` | NVIDIA Jetson AGX Orin (32 GB Unified RAM) | **`Qwen2.5-32B-Instruct` (`:8080`):** `llama-server` (`24,576` ctx, `q8_0` KV cache, Flash Attention, `--parallel 1`) for complex architecture, root-cause diagnostics, and code surgery.<br>**Vision (`:8082`):** On-demand `Qwen2.5-VL-7B` systemd socket. |
| **Edge & Gateway** | `pihole` & Workers | Raspberry Pi 4/5 (`pihole`, `appliance`, `pi4-worker-01`, optional `sandbox`) | Pi-hole DNS, Caddy reverse proxy, Tailscale Serve HTTPS gateway (trusted mobile PWA + microphone access), and lightweight edge workers. |

---

## 3. How It Works End-to-End

### A. Request Routing & Escalation (`ai-master`)
1. **Input Ingestion:** Prompts arrive via the web UI (`raphael.home`) as text, images, or voice audio. Voice audio is forwarded asynchronously to `orin-nano:8001` (`faster-whisper`) for transcription.
2. **Tier Selection (`_get_active_llm`):**
   * **Tier-1 (`z170n` 14B):** Default path for fast tool-calling loops (`cluster_health`, `rag_search`, file/shell inspection) and general queries when `z170n:8080` is online.
   * **Tier-2 (`agx-orin` 32B):** Automatically selected when a prompt involves architectural planning, multi-file refactoring/code surgery, deep debugging (`@32b` / `@strategist`), long context payloads, or when `z170n` is offline.
3. **Tool-Calling Loop:** The active model emits structured tool calls (`REGISTRY` in `~/lab-runner/tools/`), which `ai-master` executes locally or over passwordless SSH, feeding observations back until a final answer is synthesized.
4. **Voice Synthesis:** When TTS is requested, `ai-master` sends the response to `orin-nano:8880`, where `Kokoro-82M` generates speech and applies custom pitch-lift, pre-emphasis, and multi-tap stereo comb filtering (`raphael_dsp.json`).

### B. Knowledge Synchronization & RAG (`sync_rag.py`)
* `~/lab-runner/sync_rag.py` crawls Markdown and YAML files across `~/homelab-iac` and OtterWiki (`wiki.home`), chunks the text (`900` chars, `150` overlap), embeds passages via `FastEmbed`, and upserts vectors into `Qdrant` on `orin-nano:8002`.
* During inference, Raphael calls `rag_search` against `orin-nano:8002/search` to ground answers in live playbooks and wiki documentation.

### C. "Scout & Surgeon" Code Workflow
1. **Map & Scout (`orin-nano` + `z170n`):** Structural maps and `z170n` (14B) locate only the relevant functions, routes, and DOM bindings so full files never bloat the prompt.
2. **Surgeon (`agx-orin`):** `Qwen2.5-32B` receives only the targeted slices and generates minimal search-and-replace diffs.
3. **Verify & Deploy (`ai-master` + Ansible):** Syntax and contract checks run on `ai-master` before changes are committed to Git and rolled out via `ansible-playbook`.
