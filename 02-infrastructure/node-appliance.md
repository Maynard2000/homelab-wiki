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
| System / Shell | `bash`, `sudo`, `acpid`, `syslog` |
| Disk & FS tools | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security & Dev | `openssl`, `git`, `curl` |

### Privilege & Sudo Configuration

The playbook configures passwordless [sudo](/glossary#sudo) for two principals:

- **User `maynard`** — granted full `NOPASSWD: ALL` sudo rights with `!requiretty` to allow non-interactive automation.
- **Group `wheel`** — granted the same `NOPASSWD: ALL` policy.

These rules are written to `/etc/sudoers.d/wheel` (mode `0440`, owned by `root:root`) and validated with `visudo -cf` before commit. The main `/etc/sudoers` file is also ensured to include the `#includedir /etc/sudoers.d` directive.

### OpenRC Services

Because the node runs OpenRC instead of systemd, service management uses the `ansible.builtin.service` module with OpenRC semantics. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers include** — ensures `/etc/sudoers` references `/etc/sudoers.d`.
3. **Sudoers drop-in** — writes the `wheel` sudoers file with passwordless rules.
4. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. **Select node** — `appliance` is listed in the inventory as a valid deployment target.
2. **Prepare directory** — create the service directory (e.g., `/opt/<service>`).
3. **Deploy service files** — place binaries, configs, and unit files.
4. **Manage services** — use OpenRC (`rc-service`, `rc-update`) rather than `systemctl`.

> **Note:** Because this node uses OpenRC, any service deployed here will require OpenRC init scripts or runit-compatible service definitions rather than systemd unit files. This is a key difference from nodes like `agx-orin` or `maynard-Z170N-Gaming-5`, which use systemd.

### Future Plans

The node YAML declares a future role of `seaweedfs-volume`, indicating planned participation in a distributed object storage layer. No services, ports, or models are currently loaded. The node's `services.defined`, `services.detected`, and `services.future` arrays are all empty, confirming it is in a clean baseline state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for managing power events like sleep, shutdown, and thermal alerts. |
| **Alpine Linux** | A minimal, security-focused Linux distribution known for its small size and use of musl libc instead of glibc. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage servers without installing agents. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **dnsmasq** | A lightweight, combined DNS forwarder and DHCP server commonly used on small networks. |
| **drift** | A state where a node's actual configuration differs from its defined/intended configuration in the profile. |
| **init system** | The first process started at boot that manages all other services (e.g., systemd, OpenRC). |
| **iptables** | A user-space program to configure the Linux kernel's packet filtering rules (firewall). |
| **musl libc** | A lightweight, standards-compliant C library used by Alpine Linux as an alternative to glibc. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. |
| **runit** | An alternative init/service management system that uses simple directory-based service definitions. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files with fast access. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task. |
| **sudoers** | The configuration file(s) that define which users can run which commands as superuser. |
| **systemd** | The dominant init system on most modern Linux distributions; manages services via unit files. |
| **visudo** | A safe editor for sudoers files that validates syntax before saving. |
| **wheel** | A traditional Unix group name for administrative users; on Alpine, configured here for passwordless sudo. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:09 AM EST.*
