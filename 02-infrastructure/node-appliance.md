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
| Networking & security | `dnsmasq`, `iptables`, `openssh`, `openssh-client`, `openssl` |
| Filesystem & disk | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Dev & admin | `bash`, `curl`, `git`, `sudo` |

### Sudo & Access Control

The playbook enforces two critical access-control tasks:

1. **Sudoers include directive** — Ensures `/etc/sudoers` contains `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **Passwordless sudo for `maynard` and `wheel`** — Writes `/etc/sudoers.d/wheel` (mode `0440`) granting `NOPASSWD: ALL` to both the `maynard` user and the `wheel` group, with `!requiretty` to support non-interactive automation.

### OpenRC Services

Unlike the systemd-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with `update_cache: true`.
2. **[Sudoers](/glossary#sudoers) configuration** — Two tasks ensure the include directory exists and the wheel/user sudo rules are in place.
3. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog`, setting `enabled: true` and `state: started`.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure [OpenRC](/glossary#openrc) init scripts (not systemd units, which are used on other nodes).

### Port & Service Registration

Currently, no services are registered in the node's profile (`services.defined: []`). When `dnsmasq` or `iptables` rules are formalized as managed services, they will be registered in `profile_infra.yaml` with port assignments and OpenRC unit names.

### Future: SeaweedFS Volume

The `future` role `seaweedfs-volume` indicates a planned expansion into distributed object storage. This would require additional package installation, a SeaweedFS volume server configuration, and a corresponding OpenRC service unit.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that lets the OS manage power events like sleep buttons and thermal alerts. |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A mismatch between the *defined* (intended) configuration and the *detected* (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Init** | Initialization system — the first process started at boot that manages all other services. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others, serving the same role as `systemd` but with a different syntax and tooling. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for performing a task consistently. |
| **SSH** | Secure Shell — a cryptographic protocol for remote terminal access to a machine. |
| **Sudo** | "Superuser Do" — allows permitted users to run commands with elevated (root) privileges. |
| **Syslog** | The system logging facility — collects and stores log messages from the OS and applications. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word in a term. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:10 AM EST.*
