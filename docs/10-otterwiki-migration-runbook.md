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

The playbook automates the full lifecycle on `orin-nano`:

- **Installs** `docker-compose-v2` via apt.
- **Creates** `/opt/otterwiki` and `/opt/otterwiki/app-data` with owner `maynard` and mode `2775` (setgid ensures new files inherit the group).
- **Deploys** the `docker-compose.yml` file with the full service definition.
- **Ensures** the Docker systemd service is enabled and running.
- **Brings up** the stack with `docker compose up -d --remove-orphans`.
- **Enforces ownership** recursively on `app-data` after startup.
- A **handler** (`Recreate OtterWiki container`) fires `docker compose up -d --force-recreate` whenever the compose file changes, ensuring config drift is corrected automatically.

### RAG Integration (`sync_rag.py`)

OtterWiki content is indexed into the homelab's RAG pipeline. The `sync_rag.py` script in `lab-runner` collects wiki documents by SSHing into the wiki host and running a command that returns JSON page paths and text. These documents are tagged with `"source": "otterwiki"` and merged alongside docs from `homelab-iac` and `lab-runner` repos. A hash cache tracks changes so only new or modified pages are re-indexed into **Qdrant** on every commit. Deleted document paths are also sent during incremental sync to keep the vector store clean.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

1. **Author writes** a page via the OtterWiki web UI or the `wiki_write` tool.
2. **OtterWiki** auto-commits the Markdown file to its internal Git repository at `/app-data/repository`.
3. **`sync_rag.py`** runs on commit, SSHes to the wiki host, pulls page content as JSON, redacts secrets, and upserts vectors into Qdrant.
4. **RAG search** queries Qdrant and returns relevant wiki pages to the AI assistant.

### Port and Network Wiring

- **Pi-hole** on the network resolves `wiki.home` → `orin-nano`'s IP. The `pihole.yml` playbook holds the upstream IP reference; during migration, this must be updated to point to the new host.
- Port **8080** on `orin-nano` is forwarded to port **80** inside the container. No reverse proxy is needed for local access.

### Migration Procedure

When moving OtterWiki to a new node, the runbook (`migrate-otterwiki.md`) prescribes four steps:

1. **Stop** the container on the source node: `docker-compose -f /opt/otterwiki/docker-compose.yml down`.
2. **Sync data** with `rsync -aHAX --numeric-ids` to preserve UIDs/GIDs and hard links.
3. **Update Ansible** — change `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `--check --diff`.
4. **Verify** that `http://wiki.home` loads correctly, then clean up the old host.

### Systemd and Process Management

OtterWiki itself runs inside Docker, not as a native systemd unit. However, the playbook ensures the **Docker daemon** (`docker.service`) is enabled and started via `ansible.builtin.systemd`. The `unless-stopped` restart policy means the container survives host reboots without any additional systemd wrapper.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | The AI assistant uses RAG to search wiki content via Qdrant vector similarity before answering questions. |
| **UID / GID** | User ID / Group ID | The container runs as UID 1000 (`maynard`) to match host permissions and avoid file-access errors. |
| **IaC** | Infrastructure as Code | The entire OtterWiki deployment is defined in Ansible playbooks, making it reproducible and version-controlled. |
| **DNS** | Domain Name System | Pi-hole resolves `wiki.home` to the correct node IP; migration requires updating this record. |
| **SSH** | Secure Shell | `sync_rag.py` uses SSH to remotely pull wiki page content for indexing. |
| **JSON** | JavaScript Object Notation | The data format used to transfer wiki page content between the wiki host and the RAG sync script. |
| **API** | Application Programming Interface | The structured interface through which services communicate (e.g., Qdrant's upsert/query endpoints). |
| **Setgid** | Set Group ID (mode bit `2xxx`) | The `2775` permission on `app-data` ensures all new files inherit the `maynard` group automatically. |
| **Bind mount** | Host-to-container volume mapping | `/opt/otterwiki/app-data` is bind-mounted into the container so data persists across container rebuilds. |
| **rsync** | Remote Sync | Used during migration to copy wiki data between nodes while preserving permissions and hard links. |
| **TTL** | Time to Live | Relevant to DNS caching when `wiki.home` is repointed to a new node after migration. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:55 AM EST.*
