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
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Disk & FS tools | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory and writes a dedicated drop-in file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo rights. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible tasks).

### OpenRC Services

Unlike systemd-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

These are managed via `ansible.builtin.service`, which abstracts the init system and works correctly with OpenRC.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook executes in three stages:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache refresh.
2. **Sudo configuration** — `lineinfile` and `copy` modules configure sudoers with validation via `visudo -cf`.
3. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog` to ensure they are enabled and started.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new services. The standard procedure applies: select the node, prepare a directory under `/opt/<service>`, deploy secrets, and configure the service. However, because `appliance` uses OpenRC rather than systemd, service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than systemd `.service` units. The standard systemd-based deploy patterns (e.g., `deploy_mapper.yml`) do not apply directly to this node.

### Port Considerations

No ports are currently registered in the node's profile. When deploying new services, verify port availability per the SOP pre-flight checklist. The node's minimal package set means fewer default listeners, reducing port conflict risk.

### Drift Monitoring

The node's status shows `defined: active`, `detected: active`, and `drift: none`, confirming that the live state matches the Ansible-defined intent. The `loaded_models` list is empty, consistent with its role as an infrastructure node rather than an inference or compute node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (analogous to `apt` on Debian or `dnf` on Fedora). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelab use. |
| **Drift** | A divergence between the defined (intended) configuration and the detected (actual) state of a node. Zero drift means the node matches its declared configuration. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel packet filtering ruleset (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run sudo commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to systemd. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for performing routine operations. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, often used for object storage in homelab clusters. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as which users. |
| **Syslog** | The system logging facility on Linux. Records kernel and application messages for troubleshooting and auditing. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:09 AM EST.*
