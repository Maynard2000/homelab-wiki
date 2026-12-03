# Semantic Vector RAG Upgrade Plan

## Goal
Upgrade `wiki_search` from exact keyword/regex matching over SSH to semantic vector retrieval so Raphael can find relevant runbooks by concept without filling the 24,576-token context window.

## Target Architecture
- **Embeddings (z170n - 192.168.1.103):** Serve a lightweight embedding model (such as nomic-embed-text or bge-small-en-v1.5) via `llama-server` or a small systemd service using minimal VRAM alongside Qwen2.5-Coder-14B.
- **Vector Store & Indexer (sandbox - 192.168.1.99):** Store chunked Markdown embeddings in a single-file sqlite-vec database inside `/opt/otterwiki/app-data/` (zero external database daemons, keeping ai-master completely stateless).
- **Auto-Sync Hook:** Trigger a Python re-indexer via a Git post-commit hook in `/opt/otterwiki/app-data/repository` whenever pages are edited via the OtterWiki UI or `wiki_write`.
- **Raphael Tool (`~/lab-runner/tools/wiki_search.py`):** Upgrade `wiki_search.py` to embed the query via z170n and return the top 3–5 matching Markdown chunks from sandbox.
- **Deployment:** Codify the embedding service, indexer script, and Git hook in Maynard2000/homelab-iac via Ansible playbooks before applying.

## Verification
After `wiki_write` succeeds, verify it by running `wiki_search` for `sqlite-vec`.
