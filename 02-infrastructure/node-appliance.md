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
| **Disk & FS** | `dosfstools`, `e2fsprogs` |
| **Language & Tooling** | `python3`, `py3-pip`, `py3-virtualenv`, `git`, `curl` |
| **Security** | `openssl`, `sudo` |
| **Shell & Utils** | `bash` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It also ensures the `wheel` group has the same privilege level. This is managed through two mechanisms:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — a dedicated drop-in file granting `maynard` and `%wheel` full `NOPASSWD: ALL` sudo rights, with `!requiretty` to allow non-interactive sessions.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which abstracts the init system. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

These are the foundational services required for remote management, power management, and log visibility. Notably, `dnsmasq` and `iptables` are **installed but not enabled** by the playbook—reflecting the node's current state where no infrastructure services are actively registered in the profile.

---

## Deployment & Wiring

### Ansible Playbook

The `appliance.yml` playbook targets the `appliance` host with `become: true` (root escalation). It executes four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers directory inclusion** — ensures `/etc/sudoers` includes the drop-in directory.
3. **Sudoers drop-in** — writes `/etc/sudoers.d/wheel` with passwordless sudo for `maynard` and `wheel`.
4. **OpenRC service enablement** — enables and starts `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. When bringing up a new service on this node, the standard procedure applies:

1. Select `appliance` as the target node based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, as used on other nodes).

### Ports

No service ports are currently registered in the node profile. When `dnsmasq` is activated, it will bind to standard ports **53** (DNS) and **67/68** (DHCP). Port availability should be verified before enabling these services, per the SOP pre-flight checklist.

### Future Role: SeaweedFS Volume

The node has a planned future role as a `seaweedfs-volume` node for distributed storage. This role is tracked in the profile under `roles.future` and is excluded from drift calculations until actively deployed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events like power button presses. |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) to IP addresses. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **IP** | Internet Protocol — the networking protocol governing address assignment and routing. |
| **iptables** | A user-space program to configure the Linux kernel packet filtering ruleset (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others, as an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a protocol for secure remote terminal access to a machine. |
| **sudo** | "Superuser Do" — allows permitted users to execute commands with elevated (root) privileges. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages system services and boot process. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word in a term. |
| **dnsmasq** | A lightweight, combined DNS forwarder and DHCP server commonly used in small networks and homelabs. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:01 PM EST.*
