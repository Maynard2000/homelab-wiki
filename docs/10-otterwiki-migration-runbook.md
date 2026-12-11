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

The `docker-compose.yml` defines a single service called `otterwiki`. It pulls the `redimp/otterwiki:2` image, maps host port 8080 to the container's internal port 80, and bind-mounts `/opt/otterwiki/app-data` from the host into `/app-data` inside the container. The container is set to `restart: unless-stopped`, so Docker will always bring it back after a reboot or crash.

### Ansible Playbook (`otterwiki.yml`)

The playbook automates the full lifecycle:

- **Installs** `docker-compose-v2` via apt.
- **Creates** `/opt/otterwiki` and `/opt/otterwiki/app-data` with owner `maynard` and setgid mode `2775`.
- **Deploys** the compose file with the exact image, port mapping, volume mount, and environment variables.
- **Ensures** the Docker systemd service is enabled and running.
- **Brings up** the stack with `docker compose up -d --remove-orphans`.
- **Enforces ownership** recursively on `app-data` after startup.
- A **handler** (`Recreate OtterWiki container`) fires whenever the compose file changes, running `docker compose up -d --force-recreate`.

### RAG Integration (`sync_rag.py`)

OtterWiki is a source of truth for the homelab's RAG pipeline. The `sync_rag.py` script in `lab-runner` pulls wiki pages via SSH into the container, extracts their text content, redacts secrets, and indexes them into **Qdrant** (the vector database). This means every wiki page is searchable by Raphael's AI tools. The sync runs on every commit and supports incremental updates, including deletion of removed document paths.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

1. **User or AI writes** a page via the OtterWiki web UI or the `wiki_write` tool.
2. OtterWiki **auto-commits** the Markdown file to its internal Git repo at `/app-data/repository`.
3. `sync_rag.py` **SSHes** into `orin-nano`, queries the wiki container for page content, and **redacts** any secrets before indexing.
4. Chunks are **embedded and stored** in Qdrant on `orin-nano` (port `6333`), making them available for retrieval-augmented generation.

### Port Map on `orin-nano`

| Service | Port |
|---|---|
| OtterWiki (host) | 8080 |
| Qdrant | 6333 |
| STT Sidecar | 8001 |
| TTS Sidecar | 8880 |
| RAG API | 8002 |

### Migration Procedure

If `orin-nano` needs to be replaced, the runbook (`migrate-otterwiki.md`) prescribes four steps:

1. **Stop** the container on the source node with `docker-compose down`.
2. **Rsync** `/opt/otterwiki/app-data/` to the target node using `rsync -aHAX --numeric-ids` to preserve UIDs and permissions.
3. **Update** the `hosts:` field in `otterwiki.yml` and the upstream IP in `pihole.yml` to point to the new node. Verify with `ansible-playbook --check --diff`.
4. **Verify** that `http://wiki.home` loads and logins work, then clean up the old host.

### Systemd and Process Management

OtterWiki itself runs inside Docker, not as a native systemd unit. The Docker daemon (`docker.service`) is the systemd unit that must be enabled. The `unless-stopped` restart policy ensures the container survives reboots. The Ansible playbook explicitly enables and starts `docker.service` before deploying the stack.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | OtterWiki pages are indexed into Qdrant so Raphael can retrieve and cite wiki content when answering questions. |
| **UID / GID** | User ID / Group ID | The container runs as UID 1000 / GID 1000 (`maynard`) to match host permissions and avoid file-access errors. |
| **SSH** | Secure Shell | `sync_rag.py` uses SSH to reach into the wiki container and extract page content for indexing. |
| **DNS** | Domain Name System | `wiki.home` resolves via Pi-hole DNS to `orin-nano`'s IP address. |
| **IaC** | Infrastructure as Code | The entire OtterWiki deployment is defined in Ansible YAML, making it reproducible and version-controlled. |
| **STT** | Speech-to-Text | The STT sidecar on `orin-nano` (port 8001) transcribes voice input; wiki content can inform its vocabulary prompt. |
| **TTS** | Text-to-Speech | The TTS sidecar (port 8880) speaks Raphael's responses; wiki knowledge feeds the AI that generates those responses. |
| **setgid** | Set Group ID (mode `2775`) | Ensures new files in `app-data` inherit the `maynard` group, preventing permission drift. |
| **rsync** | Remote Sync | Used during migration to copy wiki data between nodes while preserving ownership and permissions. |
| **KV-cache** | Key-Value Cache | `sync_rag.py` maintains a hash cache (`HASH_CACHE`) to track which wiki pages have changed, enabling incremental syncs instead of full re-indexing. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:57 PM EST.*
