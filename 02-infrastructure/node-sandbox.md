# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and CI sandbox environment. Its defining architectural characteristic is an **immutable root filesystem** — all changes to the base OS are ephemeral and reset on reboot. This makes it ideal for testing Ansible playbooks, validating container deployments, and experimenting with services without risking permanent configuration drift.

The node runs **overlayroot** in tmpfs mode (`tmpfs:size=1536m`), meaning the root filesystem is a RAM-backed overlay on top of a read-only base image. Persistent data lives on an externally attached USB SSD mounted at `/mnt/ssd`. This separation of ephemeral OS state from persistent storage is the core design principle.

### Roles

| Role | Description |
|------|-------------|
| `staging-worker` | Pre-production testing target |
| `ci-sandbox` | CI/CD pipeline validation |
| `immutable-debian-sandbox` | Disposable OS environment |

The node is registered, active, and shows **zero drift** between defined and detected state. No LLM models are loaded — this is not an inference node.

## Configuration & Components

### Immutable Root Filesystem

The `sandbox-immutable.yml` playbook installs the `overlayroot` package and writes `/etc/overlayroot.conf`:

```ini
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After configuration, `update-initramfs -u` rebuilds the initramfs so the overlayroot hook activates at boot. To update the base OS, you must temporarily disable the overlay (`-e overlay_mode=disabled`), reboot, apply patches, then re-enable.

### USB SSD Storage

A USB-attached SSD (ASMedia `174c:55aa`) is formatted as ext4 with label `ee-ssd` and mounted at `/mnt/ssd`. The `setup_sandbox_ssd.yml` playbook handles the formatting and mounting:

```yaml
- name: Format & Persist USB SSD on Immutable Sandbox Pi
  hosts: sandbox
  become: true
  vars:
    ssd_part: /dev/sda1
    mount_point: /mnt/ssd

  tasks:
    - name: Format /dev/sda1 as ext4 (ee-ssd, nodiscard)
      community.general.filesystem:
        fstype: ext4
        dev: "{{ ssd_part }}"
        opts: -L ee-ssd -E nodiscard
        force: true

    - name: Create /mnt/ssd mount directory in active overlay
      ansible.builtin.file:
        path: "{{ mount_point }}"
        state: directory
        mode: "0755"

    - name: Mount /dev/sda1 to /mnt/ssd immediately
      ansible.posix.mount:
        path: "{{ mount_point }}"
        src: LABEL=ee-ssd
        fstype: ext4
        opts: defaults,noatime,nofail
        state: mounted

    - name: Persist mount point & fstab entry inside read-only rootfs
      ansible.builtin.shell: |
        overlayroot-chroot /bin/bash -c '
          mkdir -p {{ mount_point }}
          grep -q "LABEL=ee-ssd" /etc/fstab || echo "LABEL=ee-ssd {{ mount_point }} ext4 defaults,noatime,nofail 0 2" >> /etc/fstab
        '
      args:
        executable: /bin/bash
```

### Nginx Deployment

The `sandbox_nginx.yml` playbook deploys Nginx as a Docker container:

```yaml
- name: Deploy and Verify Nginx on sandbox-pi
  hosts: sandbox
  become: true
  gather_facts: false
  vars:
    container_name: nginx_sandbox
    container_image: nginx:alpine
    host_port: 8088
    container_port: 80

  tasks:
    - name: Ensure Docker is installed
      ansible.builtin.package:
        name: docker.io
        state: present
        update_cache: true

    - name: Add user to docker group
      ansible.builtin.user:
        name: maynard
        groups: docker
        append: true

    - name: Start Docker service
      ansible.builtin.service:
        name: docker
        state: started
        enabled: true

    - name: Run Nginx container on sandbox-pi
      community.docker.docker_container:
        name: "{{ container_name }}"
        image: "{{ container_image }}"
        pull: true
        state: started
        restart_policy: unless-stopped
        ports:
          - "{{ host_port }}:{{ container_port }}"

    - name: Wait for Nginx to respond on port 8088
      ansible.builtin.uri:
        url: "http://{{ ansible_host }}:{{ host_port }}"
        status_code: 200
        timeout: 5
      delegate_to: localhost
      become: false
      register: nginx_status
      until: nginx_status.status == 200
      retries: 10
      delay: 2

    - name: Report Nginx verification status
      ansible.builtin.debug:
        msg: "Nginx verified on {{ ansible_host }}:{{ host_port }} (HTTP {{ nginx_status.status }})"
```

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Nginx**: Port 8088
- **Samba**: Port 445 (default), 137-139 (default)

### systemd

- **overlayroot**: Managed by `overlayroot` package
- **Docker**: Managed by `docker.service`
- **Samba**: Managed by `smbd.service`

### Playbooks

- **sandbox-immutable.yml**: Configures immutable tmpfs overlayroot
- **setup_sandbox_ssd.yml**: Formats and mounts USB SSD
- **sandbox_nginx.yml**: Deploys Nginx as a Docker container

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **overlayroot**: A tool that allows you to create a writable overlay on top of a read-only root filesystem, enabling the creation of immutable systems.
- **tmpfs**: Temporary file storage that resides in RAM, providing fast access to data but losing data on reboot.
- **USB SSD**: A solid-state drive connected via USB, providing high-speed storage.
- **Docker**: An open-source platform for developing, shipping, and running applications in containers.
- **Samba**: A software suite that provides file and print services over a network using the SMB/CIFS networking protocol.
- **systemd**: A system and service manager for Linux operating systems, providing a system and service manager that runs as a background process.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:05 AM EST.*
