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
| Networking & security | `dnsmasq`, `iptables`, `openssh`, `openssl` |
| Disk & filesystem | `dosfstools`, `e2fsprogs` |
| Language & tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| System utilities | `bash`, `curl`, `git`, `sudo` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo privileges. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands on Alpine. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers configuration** — `lineinfile` ensures the include directive exists; `copy` writes the wheel sudoers drop-in with validation via `visudo -cf`.
3. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. Select `appliance` as the target node based on service requirements.
2. Verify port availability and memory budget.
3. Create the service directory (e.g., `/opt/<service>`).
4. Deploy service files and configure OpenRC init scripts (not systemd units, as on other nodes).

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` package is installed and ready for DNS/DHCP configuration but has no active service registration. When services are added, port assignments should be documented in the node's `services.defined` list in the profile YAML.

### Drift Monitoring

The node's status shows `defined: active`, `detected: active`, and `drift: none`, meaning the live system matches the declared intent exactly. The `loaded_models` list is empty, consistent with its role as a non-compute infrastructure node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power, sleep states, and hardware events. `acpid` is the daemon that listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server designed for small networks. |
| **Drift** | The difference between a node's declared configuration (defined state) and its actual running state (detected state). Zero drift means they match. |
| **IPTSLES** | IP Tables — a user-space utility for configuring the Linux kernel's packet filtering, NAT, and other network rules. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others as an alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files, often used for object storage in homelabs. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH / SSHD** | Secure Shell — a protocol for encrypted remote terminal access. `sshd` is the server daemon that accepts connections. |
| **Syslog** | The system logging facility on Unix-like systems; collects and stores log messages from the OS and applications. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users may run which commands as superuser. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:30 PM EST.*
