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

- **Installs** `docker-compose-v2` via apt.
- **Creates** `/opt/otterwiki` and `/opt/otterwiki/app-data` owned by `maynard` with mode `2775` (setgid ensures new files inherit the group).
- **Deploys** the `docker-compose.yml` file from inline content.
- **Ensures** the Docker systemd service is enabled and running.
- **Brings up** the stack with `docker compose up -d --remove-orphans`.
- **Enforces ownership** recursively on `app-data` after startup.
- A **handler** (`Recreate OtterWiki container`) fires `--force-recreate` whenever the compose file changes.

### RAG Integration (`sync_rag.py`)

OtterWiki is wired into the homelab's RAG pipeline. The `sync_rag.py` script in `lab-runner` collects wiki documents by SSH-ing into the wiki host, running a command that returns JSON page paths and text. These documents are tagged with `"source": "otterwiki"`, redacted for secrets, and indexed into **Qdrant** (the vector database) alongside docs from `homelab-iac` and `lab-runner`. This means every wiki page is searchable via the homelab's AI assistant.

Recent commits confirm OtterWiki is included in both `sync_rag` and Qdrant sync on every commit, and deleted document paths are propagated during incremental syncs to keep the index clean.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

1. **Ansible** targets `orin-nano` (defined in `inventory.ini`), escalates with `become: true`.
2. The playbook installs dependencies, creates directories, writes the compose file, and starts the container.
3. **Pi-hole** (or the reverse-proxy layer) routes `wiki.home` → `orin-nano:8080`.

### Data Flow

- **Writes**: User edits → OtterWiki web UI → Git commit in `/app-data/repository` → persisted on host via bind mount.
- **Reads (AI)**: `sync_rag.py` → SSH to wiki host → JSON page dump → redact → embed → upsert into Qdrant on `orin-nano:6333`.
- **Reads (human)**: Browser → `wiki.home` → Pi-hole DNS → `orin-nano:8080` → OtterWiki container port 80.

### Migration Path

The runbook (`migrate-otterwiki.md`) documents a four-step migration:

1. `docker-compose down` on the source node.
2. `rsync -aHAX --numeric-ids` to copy `/opt/otterwiki/app-data/` to the target.
3. Update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`.
4. Apply playbooks, verify `http://wiki.home` loads, clean up old host.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | The AI assistant queries Qdrant for relevant wiki pages before answering—OtterWiki is a primary source. |
| **DNS** | Domain Name System | Pi-hole resolves `wiki.home` to the correct node IP. |
| **UID/GID** | User ID / Group ID | Container runs as UID 1000 (`maynard`) to match host file ownership. |
| **SSH** | Secure Shell | `sync_rag.py` uses SSH to pull wiki content remotely. |
| **IaC** | Infrastructure as Code | The entire OtterWiki deployment is declarative Ansible—no manual setup. |
| **setgid** | Set Group ID (mode `2775`) | Ensures all new files in `app-data` inherit the `maynard` group automatically. |
| **bind mount** | Host directory mounted into container | Persists wiki data on the host filesystem outside the container lifecycle. |
| **rsync** | Remote Sync | Used during migration to copy data with permissions intact. |
| **JSON** | JavaScript Object Notation | The wire format for wiki page content exchanged between SSH and `sync_rag.py`. |
| **API** | Application Programming Interface | OtterWiki exposes a web interface; `sync_rag` consumes its data programmatically. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:11 AM EST.*
