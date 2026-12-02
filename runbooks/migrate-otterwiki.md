# Migrate OtterWiki

## Step 1: Stop Container on Source
```bash
docker-compose -f /opt/otterwiki/docker-compose.yml down
```

## Step 2: Sync Data Directory
```bash
rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ <target-node-ip>:/opt/otterwiki/app-data/
```

## Step 3: Update Ansible Playbooks
- Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml`
- Update the upstream IP in `~/homelab-iac/playbooks/pihole.yml`

## Step 4: Verify and Apply Playbooks
```bash
ansible-playbook ~/homelab-iac/playbooks/otterwiki.yml --check --diff
ansible-playbook ~/homelab-iac/playbooks/pihole.yml --check --diff
ansible-playbook ~/homelab-iac/playbooks/otterwiki.yml
ansible-playbook ~/homelab-iac/playbooks/pihole.yml
```

## Step 5: Verify OtterWiki
- Ensure `http://wiki.home` loads pages and logins
- Clean up the old host if everything is verified
