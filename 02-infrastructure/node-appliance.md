# Compute Node: appliance

## Purpose & Architecture

The `appliance` node is a lightweight, diskless Alpine Linux machine within the homelab cluster. It fulfills a focused operational niche: providing essential infrastructure services—specifically DNS/DHCP resolution via `dnsmasq` and packet filtering via `iptables`—while maintaining a minimal footprint. The node is intentionally designed to be always-on and resource-efficient, making it ideal for foundational network tasks that demand high availability without heavy compute overhead.

Architecturally, the node diverges from the rest of the cluster in two key ways. First, it runs **Alpine Linux**, a security-oriented, minimal distribution that reduces attack surface and resource consumption. Second, it uses **OpenRC** as its init system rather than `systemd`, which is standard on the other nodes. This distinction requires separate service management workflows and is reflected in the Ansible automation.

The node is currently registered and active with no configuration drift. Its defined role is `diskless-alpine-node`, and it has a planned future role as a `seaweedfs-volume` node for distributed storage. No services are currently registered in the profile, though `dnsmasq` and `iptables` are installed and available for use.

---

## Configuration & Components

### Node Profile

| Property | Value |
|---|---|
| Hostname | `appliance` |
| Defined role | `diskless-alpine-node` |
| Future role | `seaweedfs-volume` |
| OS | Alpine Linux |
| Init system | OpenRC |
| Status | active, no drift |
| Registered services | none |

### Installed Packages

The `appliance.yml` Ansible playbook provisions the node using `community.general.apk` to install a curated set of baseline packages. These packages are grouped by function below:

| Category | Packages |
|---|---|
| **Networking** | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| **Disk & FS tools** | `dosfstools`, `e2fsprogs` |
| **Language & tooling** | `python3`, `py3-pip`, `py3-virtualenv`, `git`, `curl` |
| **Security & access** | `openssl`, `sudo`, `bash` |

### Privilege Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group by writing a dedicated file at `/etc/sudoers.d/wheel` (mode `0440`). It also ensures the main `/etc/sudoers` file includes the `#includedir /etc/sudoers.d` directive. Both files are validated with `visudo -cf` to prevent syntax errors.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers directory inclusion** — ensures `/etc/sudoers` references `/etc/sudoers.d`.
3. **Passwordless sudo rules** — deploys `/etc/sudoers.d/wheel` with NOPASSWD rules for `maynard` and `wheel`.
4. **OpenRC service enablement** — starts and enables `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the cluster's Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), deploy service files, and configure the appropriate init system. On this node, that means creating **OpenRC init scripts** rather than `systemd` unit files—a critical distinction when deploying new services here.

### Future Plans

The node YAML declares a future role of `seaweedfs-volume`, indicating a planned expansion into distributed object storage. No services are currently defined, detected, or planned in the services list, so any future deployment will require explicit profile updates.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button presses). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on `musl libc` and `busybox`. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Often used in small networks and homelabs. |
| **Drift** | A state-management concept: the difference between what is *defined* (intended configuration) and what is *detected* (actual running state). Zero drift means the node matches its declared profile. |
| **Iptables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive that allows a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd`, it manages services via `rc-service` and `rc-update`. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files, often used for object storage with S3-compatible APIs. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for performing a task consistently. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. |
| **Visudo** | A tool that validates and edits the `/etc/sudoers` file, preventing syntax errors that could lock out access. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:29 AM EST.*
