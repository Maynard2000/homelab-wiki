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
| Networking & Security | `dnsmasq`, `iptables`, `openssh`, `openssl` |
| System & Disk | `dosfstools`, `e2fsprogs`, `acpid` |
| Language & Tooling | `python3`, `py3-pip`, `py3-virtualenv`, `git`, `curl` |
| Access & Privileges | `bash`, `sudo`, `openssh-client` |

### Privilege Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group by writing a dedicated file to `/etc/sudoers.d/wheel`. It also ensures that `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`. This grants the operator full root access without interactive password prompts, which is essential for automated Ansible runs on a headless appliance.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are the minimum services required for a manageable, observable appliance node.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—running it repeatedly will converge the node to the defined state without side effects.

**Key tasks in order:**

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers directory inclusion** — `lineinfile` ensures `/etc/sudoers` references `/etc/sudoers.d`.
3. **Passwordless sudo** — `copy` writes `/etc/sudoers.d/wheel` with `maynard` and `%wheel` NOPASSWD rules.
4. **Service enablement** — `service` module enables and starts `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), and deploy. However, since the node uses OpenRC, any new service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than `systemd` unit files. This is a critical distinction—playbooks targeting other nodes that use `ansible.builtin.systemd` will not work here.

### Ports & Network

No services are currently registered in the node profile with defined ports. The `dnsmasq` service, if activated, would bind to the standard DNS ports (53/UDP, 53/TCP). The `iptables` rules operate at the kernel netfilter level and do not require a dedicated port. Any future service deployment should verify port availability per the SOP pre-flight checklist.

### Drift & Status

The node's status is clean: defined, detected, and future states all read `active` with `drift: none`. No loaded models are tracked. The node is in a stable, converged state and requires no immediate remediation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power, sleep states, and hardware events. The `acpid` daemon listens for ACPI events like power button presses. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **Drift** | A divergence between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the node matches its declared profile exactly. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init** | Initialization system — the first process started at boot that manages all other services. This cluster uses `systemd` on most nodes but `OpenRC` on `appliance`. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. Essential for automated Ansible provisioning. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and Gentoo. It manages services via scripts in `/etc/init.d/` and the `rc-service` / `rc-update` commands. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The homelab's Service Bringup SOP defines the steps for deploying new services on any node. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a future role as a `seaweedfs-volume` node for cluster storage. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. Best practice is to use drop-in files in `/etc/sudoers.d/`. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. It uses unit files (`.service`, `.timer`, etc.) to define services. |
| **Wheel** | A traditional Unix group name for system administrators. On Alpine, membership in `wheel` grants sudo access when configured in sudoers. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:43 PM EST.*
