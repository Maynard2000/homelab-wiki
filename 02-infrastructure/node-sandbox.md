# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi designed for staging and CI/CD environments. Its key architectural features include:

1. **Immutable Root Filesystem**: The root filesystem is ephemeral and resets on reboot, ensuring that all changes are discarded. This is achieved using `overlayroot` in tmpfs mode, with persistent data stored on an externally attached USB SSD.

2. **Persistent Storage**: A USB-attached SSD (ASMedia `174c:55aa`) is formatted as ext4 and mounted at `/mnt/ssd`. This allows for persistent storage of data that needs to survive reboots.

3. **Overlayroot**: The `overlayroot` package is used to create a writable overlay on top of a read-only base image. This setup ensures that the OS remains unchanged between reboots, making it ideal for testing and development.

4. **Roles**: The node is configured with specific roles, including `staging-worker`, `ci-sandbox`, and `immutable-debian-sandbox`, each serving a distinct purpose in the homelab environment.

## Configuration & Components

### Immutable Root Filesystem

The `sandbox-immutable.yml` playbook configures the immutable root filesystem using `overlayroot`:

```yaml
- name: Configure immutable tmpfs overlayroot on Debian sandbox
  hosts: sandbox
  become: true
  vars:
    overlay_mode: "tmpfs:size=1536m"
  tasks:
    - name: Install overlayroot package
      ansible.builtin.apt:
        name: overlayroot
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Configure /etc/overlayroot.conf
      ansible.builtin.copy:
        dest: /etc/overlayroot.conf
        owner: root
        group: root
        mode: "0644"
        content: |
          # Managed by ~/homelab-iac/playbooks/sandbox-immutable.yml
          # Reboot resets all root filesystem changes back to clean base image.
          # To update base OS: run with -e overlay_mode=disabled, reboot, patch, and re-enable.
          overlayroot_cfgdisk="disabled"
          overlayroot="{{ overlay_mode }}"
      register: overlay_cfg

    - name: Rebuild initramfs so overlayroot hook is active at boot
      ansible.builtin.command: update-initramfs -u
      when: overlay_cfg.changed and not ansible_check_mode
      changed_when: true
```

### Persistent Storage

The `setup_sandbox_ssd.yml` playbook formats and mounts the USB SSD:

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

### Services

The `enable_sandbox_services.yml` playbook enables and starts necessary services:

```yaml
- name: Enable Docker & Samba Services Permanently on Sandbox
  hosts: sandbox
  become: true
  vars:
    ssd_dir: /mnt/ssd

  tasks:
    - name: Enable docker and smbd inside read-only rootfs
      ansible.builtin.shell: |
        overlayroot-chroot /bin/bash -c '
          systemctl enable docker.service smbd.service
        '
      args:
        executable: /bin/bash

    - name: Start docker and smbd services now
      ansible.builtin.service:
        name: "{{ item }}"
        state: started
        enabled: true
      loop:
        - docker
        - smbd

    - name: Start ee-kanban-web container
      ansible.builtin.command:
        cmd: docker compose up -d
        chdir: "{{ ssd_dir }}/ee-kanban"
      changed_when: false
```

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8088**: Nginx web server
- **8080**: Llama server
- **6333**: Qdrant vector database
- **8002**: Raphael-RAG service

### Systemd

- **docker.service**: Manages Docker containers
- **smbd.service**: Manages Samba file sharing
- **ee-kanban-web.service**: Manages the Kanban web server

### Playbooks

- **deploy_ee_kanban_sandbox.yml**: Configures authenticated Samba and web server
- **enable_sandbox_services.yml**: Enables and starts necessary services
- **fix_sandbox_usb_quirk.yml**: Fixes USB storage quirks
- **sandbox-immutable.yml**: Configures immutable root filesystem
- **sandbox_nginx.yml**: Deploys and verifies Nginx
- **setup_sandbox_ssd.yml**: Formats and mounts USB SSD

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **overlayroot**: A package that allows creating a writable overlay on top of a read-only root filesystem, enabling immutable root filesystems.
- **tmpfs**: A temporary filesystem that stores data in volatile memory (RAM), which is lost when the system reboots.
- **SSD**: Solid-state drive, a type of non-volatile storage device that uses solid-state memory to store data persistently.
- **USB**: Universal Serial Bus, a standard interface that allows devices to communicate with a computer.
- **Samba**: A software suite that provides file and print services over a network using the SMB/CIFS protocol.
- **Docker**: An open-source platform that automates the deployment, scaling, and management of applications using containers.
- **systemd**: A system and service manager for Linux operating systems, designed to replace the traditional SysV init system.
- **Ansible**: An open-source automation tool that automates application deployment, configuration management, and application orchestration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:26 PM EST.*
