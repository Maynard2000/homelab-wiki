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
| **Python tooling** | `python3`, `py3-pip`, `py3-virtualenv` |
| **Security** | `openssl` |
| **Shell & admin** | `bash`, `curl`, `git`, `sudo` |

### Sudoers Configuration

The playbook enforces two sudoers hardening steps:

1. **Include directory:** Ensures `/etc/sudoers` contains the line `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **Passwordless sudo:** Writes `/etc/sudoers.d/wheel` granting `maynard` and the `wheel` group full `NOPASSWD: ALL` sudo access, with `!requiretty` set for `maynard`.

### OpenRC Services

Unlike the `systemd`-based nodes, `appliance` manages services through **OpenRC**. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

These are managed via `ansible.builtin.service`, which abstracts the init system and delegates to OpenRC on Alpine.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes in sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure sudo access.
3. **Service enablement** — `ansible.builtin.service` loop enables and starts `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` based on service requirements (lightweight, always-on).
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units).

> **Note:** Because `appliance` uses OpenRC, service unit files must follow OpenRC conventions (`/etc/init.d/<service>` scripts) rather than the `systemd` `.service` unit files used on other cluster nodes.

### Future Role: SeaweedFS Volume

The node YAML declares a future role of `seaweedfs-volume`, indicating a planned expansion into distributed object storage. This role is not yet active and is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button presses). |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name specifying a host's exact location (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **IP** | Internet Protocol — the networking standard governing address assignment and routing. |
| **iptables** | A user-space utility for configuring Linux kernel packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others, serving the same role as `systemd` but with a different syntax and tooling. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access to a machine. |
| **sudo** | "Superuser Do" — allows permitted users to execute commands with elevated (root) privileges. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, SSH). |
| **visudo** | A safe editor for sudoers files that validates syntax before saving, preventing lockouts from misconfiguration. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:12 AM EST.*
