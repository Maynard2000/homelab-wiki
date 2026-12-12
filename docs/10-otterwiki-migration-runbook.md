# Service Deep-Dive: OtterWiki

## 1. What Is Installed and Configured

OtterWiki is a lightweight, self-hosted Markdown wiki running as a Docker container on the **orin-nano** node. It serves the homelab's internal knowledge base at `http://wiki.home` on port **8080**. The entire stack is managed through the Ansible playbook `otterwiki.yml` in the `homelab-iac` repository and uses a bind-mounted directory for persistent data storage.

| Attribute | Value |
|---|---|
| **Service** | OtterWiki (`redimp/otterwiki:2`) |
| **Host node** | `orin-nano` |
| **URL** | `http://wiki.home` |
| **Port** | 8080 (host) → 80 (container) |
| **Data directory** | `/opt/otterwiki/app-data` |
| **Compose file** | `/opt/otterwiki/docker-compose.yml` |
| **Ansible playbook** | `homelab-iac/playbooks/otterwiki.yml` |
| **Container user/group** | UID 1000 / GID 1000 (`maynard`) |
| **Directory permissions** | `2775` (setgid, owner+group rwx) |
| **Restart policy** | `unless-stopped` |
| **Timezone** | `America/New_York` |

---

## 2. What Each Component Does in Plain English

### OtterWiki Container

OtterWiki is a Markdown-based wiki engine. It stores all pages as files in a Git-backed repository inside the container at `/app-data/repository`. When you write or edit a page through the web UI (or via the `wiki_write` tool), changes are auto-committed to that repository. This gives you version history, easy backups, and human-readable content on disk.

### Docker Compose Stack

The `docker-compose.yml` defines a single service called `otterwiki`. It pulls the `redimp/otterwiki:2` image, maps host port 8080 to the container's internal port 80, and bind-mounts `/opt/otterwiki/app-data` from the host into `/app-data` inside the container. The container is set to `restart: unless-stopped`, so Docker will bring it back after a reboot or crash without manual intervention.

### Ansible Playbook (`otterwiki.yml`)

The playbook automates the full lifecycle:

- **Installs** `docker-compose-v2` via apt if not already present.
- **Creates** the directory tree `/opt/otterwiki/` and `/opt/otterwiki/app-data/` with ownership set to `maynard` and mode `2775` (setgid ensures new files inherit the group).
- **Deploys** the compose file with the full service definition inline.
- **Ensures** the Docker systemd service is enabled and running.
- **Brings up** the stack with `docker compose up -d --remove-orphans`.
- **Enforces ownership** recursively on `app-data` after deployment.
- A **handler** (`Recreate OtterWiki container`) fires `docker compose up -d --force-recreate` whenever the compose file changes, ensuring config drift is corrected automatically.

### RAG Integration (`sync_rag.py`)

OtterWiki content is indexed into the homelab's Retrieval-Augmented Generation pipeline. The `sync_rag.py` script in `lab-runner` collects wiki documents by SSHing into the wiki host and running a command that returns JSON page paths and text. These documents are tagged with `"source": "otterwiki"` and merged alongside `homelab-iac` and `lab-runner` repo docs. A hash cache tracks changes so only modified or deleted pages are re-synced to Qdrant on each commit.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

1. **Author writes** a page via the web UI or the `wiki_write` tool → OtterWiki auto-commits to its internal Git repo at `/app-data/repository`.
2. **`sync_rag.py`** runs on commit (triggered by the lab-runner harness), SSHes to the wiki host, collects page text as JSON, redacts secrets, and upserts vectors into **Qdrant** on `orin-nano` (port `6333`).
3. **Deleted pages** are also sent during incremental sync so stale vectors are pruned from Qdrant.
4. **Raphael** queries Qdrant via `rag_search` to retrieve relevant wiki context when answering questions.

### Port Map on `orin-nano`

| Service | Port | Protocol |
|---|---|---|
| OtterWiki | 8080 | HTTP |
| Qdrant | 6333 | HTTP/gRPC |
| STT Sidecar | 8001 | HTTP |
| TTS Sidecar | 8880 | HTTP |
| RAG API | 8002 | HTTP |

### Migration Procedure

If the wiki needs to move to a new node, the runbook (`migrate-otterwiki.md`) prescribes:

1. **Stop** the container on the source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Rsync** data with UID preservation: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. **Update** `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml` to point to the new node.
4. **Verify** with `ansible-playbook --check --diff`, then apply and confirm `http://wiki.home` loads correctly.

### Systemd & Process Hierarchy

OtterWiki itself runs inside Docker, so it is not a standalone systemd unit. However, the **Docker daemon** on `orin-nano` is managed as a systemd service (`docker.service`), which the playbook ensures is `enabled: true` and `state: started`. The container's `unless-stopped` restart policy means Docker will relaunch OtterWiki automatically on boot or crash.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | OtterWiki pages are indexed into Qdrant so Raphael can retrieve relevant knowledge when answering questions. |
| **IaC** | Infrastructure as Code | The entire OtterWiki deployment is declaratively defined in Ansible playbooks—no manual SSH setup required. |
| **UID / GID** | User ID / Group ID | The container runs as UID 1000 (`maynard`) to match host file ownership and avoid permission errors. |
| **setgid** | Set Group ID (mode `2775`) | Ensures all new files in `app-data` inherit the `maynard` group, preventing permission drift. |
| **rsync** | Remote Sync | Used during migration to copy wiki data between nodes while preserving numeric UIDs and permissions. |
| **Qdrant** | — (vector DB product name) | Stores embeddings of wiki pages for semantic search by the RAG pipeline. |
| **STT** | Speech-to-Text | The STT sidecar on `orin-nano` (port 8001) transcribes voice input; wiki content helps it understand homelab vocabulary. |
| **TTS** | Text-to-Speech | The TTS sidecar (port 8880) speaks Raphael's responses; wiki context informs what it says. |
| **DNS** | Domain Name System | Pi-hole resolves `wiki.home` to `orin-nano`'s IP; migration requires updating the Pi-hole upstream. |
| **gRPC** | gRPC Remote Procedure Call | Qdrant exposes gRPC on port 6333 for high-performance vector queries from the RAG pipeline. |
| **hash cache

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:28 PM EST.*
