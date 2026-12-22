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

| Function | Packages |
|---|---|
| Networking & security | `dnsmasq`, `iptables`, `openssl` |
| Shell & access | `bash`, `sudo`, `openssh`, `openssh-client` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Disk & filesystem | `dosfstools`, `e2fsprogs` |
| Utilities | `curl`, `git` |

### Privilege Delegation

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group by writing a dedicated file at `/etc/sudoers.d/wheel` (mode `0440`). It also ensures the main `/etc/sudoers` file includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`. This mirrors the access pattern used across the cluster while keeping sudoers fragments modular.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which abstracts the init system. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—running it repeatedly will not duplicate packages or sudoers entries.

**Key tasks in order:**

1. **Package installation** — `community.general.apk` installs all baseline packages with `update_cache: true` to ensure the package index is fresh.
2. **Sudoers directory inclusion** — `ansible.builtin.lineinfile` ensures `/etc/sudoers` references `/etc/sudoers.d`.
3. **Sudoers fragment** — `ansible.builtin.copy` writes `/etc/sudoers.d/wheel` with passwordless sudo rules for `maynard` and `wheel`.
4. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog` to enable and start them.

### Service Bringup

Per the cluster's Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` as the target node based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure [OpenRC](/glossary#openrc) init scripts (not [systemd](/glossary#systemd) units, which are used on other nodes).

### Ports & Network

No services are currently registered in the node's profile with defined ports. The installed `dnsmasq` package will use standard DNS ports (53/UDP, 53/TCP) and DHCP (67/UDP) when activated. The `iptables` package provides packet filtering without binding ports.

### Future Role: SeaweedFS Volume

The node's `future` role is `seaweedfs-volume`, indicating a planned expansion into distributed object storage. When activated, this will require additional package installation, OpenRC service configuration, and port registration in the node's profile YAML.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power events (sleep, shutdown buttons, thermal events). `acpid` is the daemon that listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on `musl libc` and `busybox`. Commonly used in containers and minimal deployments due to its small footprint. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. It is agentless—no software needs to be installed on the target node beyond SSH. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System. Translates human-readable domain names (e.g., `wiki.home`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **Drift** | A state-management concept meaning the difference between the *defined* (intended) configuration and the *detected* (actual) state of a node. "No drift" means the node matches its declared profile exactly. |
| **FQDN** | Fully Qualified Domain Name. The complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Idempotent** | A property of operations that produce the same result whether run once or multiple times. Ansible playbooks are designed to be idempotent. |
| **Init system** | The first process (PID 1) that starts on boot and manages other services. This node uses OpenRC; most other cluster nodes use `systemd`. |
| **IP** | Internet Protocol. The addressing system (e.g., `192.168.1.x`) that allows devices to communicate on a network. |
| **iptables** | A user-space program to configure the Linux kernel's packet filtering rules (firewall). It controls incoming, outgoing, and forwarded network traffic. |
| **NOPASSWD** | A sudoers directive that allows a user to run commands as root without entering a password. Used here for `maynard` and the `wheel` group. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. It manages system services and runlevels, serving the same role as `systemd` on other distros. |
| **SeaweedFS** | An open-source distributed file system designed for storing large amounts of small files. The planned `seaweedfs-volume` role would make this node a storage volume server. |
| **SSH** | Secure Shell. A cryptographic protocol for secure remote login and command execution. `openssh` provides the server; `openssh-client` provides the client tools. |
| **sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:42 PM EST.*
