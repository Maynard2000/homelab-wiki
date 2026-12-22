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

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group by writing a dedicated file to `/etc/sudoers.d/wheel`. It also ensures that `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive so that drop-in sudoers fragments are honored. Both files are validated with `visudo -cf` to prevent syntax errors from locking out access.

### OpenRC Services

Because the node runs OpenRC instead of `systemd`, service management uses the `ansible.builtin.service` module, which delegates to OpenRC on Alpine. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are the foundational services required for remote operability and basic system health. No application-level services (such as `dnsmasq` or `iptables` rules) are currently enabled via the playbook—they are installed but not yet configured as running services.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers include** — ensures `/etc/sudoers` references `/etc/sudoers.d`.
3. **Sudoers drop-in** — writes `/etc/sudoers.d/wheel` with passwordless sudo for `maynard` and `wheel`.
4. **Service enablement** — enables and starts `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. When bringing up a new service on this node, the standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), and deploy. However, because this node uses OpenRC rather than `systemd`, any new service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/` and managed with `rc-service` / `rc-update`) rather than `systemd` unit files. This is a critical distinction—playbooks that deploy `systemd` units (such as `deploy_mapper.yml`) will **not** work on this node without adaptation.

### Future Role: SeaweedFS Volume

The node YAML declares a future role of `seaweedfs-volume`, indicating a planned expansion into distributed object storage. When this role is activated, it will likely require additional packages, persistent storage mounts, and a new OpenRC service definition for the SeaweedFS volume server process.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power states and receive hardware events (e.g., power button press). |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server commonly used on small networks and homelabs. |
| **IPTABLES** | A user-space utility for configuring the Linux kernel packet filtering ruleset (firewall, NAT, etc.). |
| **INIT** | The first process started at boot; responsible for managing all other processes and services. |
| **OPENRC** | A system init system and service manager used by Alpine Linux and others; an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SUDOERS** | The configuration file(s) that define which users may run commands as other users (typically root) via `sudo`. |
| **SYSTEMD** | The default init system and service manager on most modern Linux distributions; uses unit files instead of init scripts. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:08 AM EST.*
