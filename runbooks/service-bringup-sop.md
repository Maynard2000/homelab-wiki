## Service Bringup Standard Operating Procedure

### Purpose & Scope
This SOP outlines the steps to bring up a new service on the homelab cluster. It applies to all nodes and services that require manual setup.

### Pre-Flight Checklist
- **Node Selection:** Choose a node based on the service requirements (e.g., CPU, RAM, GPU).
- **Memory/VRAM Budget:** Ensure the node has sufficient resources.
- **Port Availability:** Verify that the required ports are not in use.
- **Secrets Handling:** Securely manage any secrets or credentials.

### Step-by-Step Procedure
1. **Select Node:** Based on the service requirements, select a node from the inventory (e.g., `pihole`, `maynard-ThinkPad-P53`, `sandbox`, `ai-master`, `maynard-Z170N-Gaming-5`, `agx-orin`, `appliance`, `pi4-worker-01`).
2. **Prepare Directory:** Create the service directory on the selected node (e.g., `/opt/<service>`).
3. **Deploy Service:** Use Ansible playbooks to deploy the service (e.g., `~/homelab-iac/playbooks/<service>.yml`).
4. **Start Service:** Ensure the service is started and enabled using the appropriate init system (systemd or OpenRC).
5. **Verify Service:** Check the service status and logs to ensure it is running correctly.

### Verification & Rollback
- **Health Check:** Run a health check command to verify the service is functioning.
- **Logs:** Review the service logs for any errors or warnings.
- **Rollback:** If issues are found, rollback the service deployment and troubleshoot.

### Post-Deployment Hygiene
- **Git Commit:** Commit the changes to the `homelab-iac` repository.
- **Update Wiki:** Link the runbook in `home.md` and update the `services/` section.
- **Reindex:** Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index.
