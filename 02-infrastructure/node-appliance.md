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
| Security | `openssl`, `sudo` |
| Filesystem | `dosfstools`, `e2fsprogs` |
| Dev tooling | `bash`, `curl`, `git`, `python3`, `py3-pip`, `py3-virtualenv` |

The filesystem tools (`dosfstools`, `e2fsprogs`) support diskless boot operations and media preparation. The Python toolchain (`python3`, `py3-pip`, `py3-virtualenv`) enables Ansible bootstrapping and future scripting needs.

### Sudoers Configuration

The playbook enforces two sudoers rules:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` to support non-interactive Ansible runs.

### OpenRC Services

The playbook enables and starts three essential OpenRC services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is configured via `appliance.yml`, which targets `hosts: appliance` with `become: true` for root escalation. The playbook runs four tasks in sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers include** — `ansible.builtin.lineinfile` ensures the include directive exists.
3. **Sudoers drop-in** — `ansible.builtin.copy` writes the wheel/maynard passwordless rule.
4. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, `syslog`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies: select the node, prepare a directory under `/opt/<service>`, deploy secrets, and configure the service. Since `appliance` uses OpenRC rather than `systemd`, service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than systemd `.service` units.

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` service, once activated, would bind standard DNS ports (53/UDP, 53/TCP) and optionally DHCP (67/UDP). Port availability should be verified before enabling these services per the SOP pre-flight checklist.

### Drift Status

The node reports **zero drift**: defined, detected, and future states all align. The `diskless-alpine-node` role is both defined and detected, confirming the node is operating as intended. The `seaweedfs-volume` future role is planned but not yet active.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. The `acpid` daemon listens for ACPI events (e.g., power button presses). |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates domain names (e.g., `homelab.local`) to IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **Drift** | The difference between a node's *defined* state (what the operator intends) and its *detected* state (what is actually running). Zero drift means the node matches its configuration exactly. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other minimal distributions. It manages services via scripts in `/etc/init.d/`, unlike `systemd` which uses unit files. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The homelab's Service Bringup SOP defines the steps for deploying new services on any node. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files. The `appliance` node has a planned future role as a `seaweedfs-volume` server. |
| **Sudoers** | The configuration file(s) that control which users can run commands as root or other users. Managed in `/etc/sudoers` and `/etc/sudoers.d/`. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:15 PM EST.*
