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
| Storage & FS | `dosfstools`, `e2fsprogs` |
| Runtime & Dev | `python3`, `py3-pip`, `py3-virtualenv`, `git` |
| Security | `openssl`, `sudo` |
| Shell & Utils | `bash`, `curl` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting full NOPASSWD sudo to both `maynard` and the `wheel` group. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, SSH without TTY).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

These three services form the operational baseline. Any additional services (such as `dnsmasq` or firewall rules) must be enabled and configured separately, either manually or through future playbook extensions.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook, which targets the `appliance` host group with `become: true` for root-level access. The playbook executes four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers include** — ensures `/etc/sudoers` references `/etc/sudoers.d` for drop-in configs.
3. **Sudoers drop-in** — writes `/etc/sudoers.d/wheel` with passwordless sudo rules, validated with `visudo -cf`.
4. **Service enablement** — enables and starts `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. Select `appliance` as the target node based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, which are not available on this node).
4. Enable and start the service via `rc-service` or the Ansible `service` module.

### Ports & Network

No services are currently registered in the node profile with defined ports. The `dnsmasq` service, once enabled, will bind to the standard DNS port **53** (UDP/TCP) and DHCP port **67** (UDP). The `iptables` rules operate at the kernel level and do not require a dedicated port. Any future service deployments should verify port availability per the SOP pre-flight checklist.

### Drift & Status

The node reports **no drift** between defined and detected state. Both `defined` and `detected` roles match (`diskless-alpine-node`), and the status is `active` across all dimensions. The `seaweedfs-volume` future role is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power events (sleep, shutdown on button press). |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | The difference between the operator-defined desired state and the machine-detected actual state. Zero drift means the node matches its intended configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `appliance.homelab.local`). |
| **Init** | Initialization system — the first process started at boot that manages all other services. This node uses OpenRC; most others use systemd. |
| **IP** | Internet Protocol — the addressing system (e.g., `192.168.x.x`) that identifies devices on a network. |
| **iptables** | A user-space program that configures the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux, an alternative to systemd. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task. |
| **SSH / SSHD** | Secure Shell — a protocol for encrypted remote terminal access. `sshd` is the server daemon that accepts connections. |
| **Sudo** | "Superuser Do" — allows permitted users to execute commands with elevated (root) privileges. |
| **Syslog** | The system logging service that collects and stores log messages from the OS and applications. |
| **TTY** | Teletypewriter — in modern contexts, a text-based terminal session. `!requiretty` allows sudo without an interactive terminal. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:57 PM EST.*
