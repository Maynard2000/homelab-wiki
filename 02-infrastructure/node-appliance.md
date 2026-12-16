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
| **Language & tooling** | `python3`, `py3-pip`, `py3-virtualenv`, `git`, `curl` |
| **Security & access** | `openssl`, `sudo`, `bash` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets the `appliance` host group with `become: true` for root-level access. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — Ensures the sudoers include directive exists, then deploys the wheel/maynard NOPASSWD rule with `visudo` validation.
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog` to enable and start each via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` from the inventory based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units).

### Port & Network Notes

No services are currently registered in the node profile with defined ports. When `dnsmasq` is activated, it will bind to the standard DNS port **53** (UDP/TCP) and DHCP port **67/UDP**. These should be verified as available before enabling the service.

### Drift Status

The node reports **zero drift**—defined state matches detected state. The `loaded_models` list is empty, consistent with its role as a lightweight infrastructure node rather than an inference or compute host.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press, lid close). |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) to IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **Drift** | The difference between a node's *defined* (intended) state and its *detected* (actual) state. Zero drift means the node matches its configuration exactly. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. Used here for automation convenience. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (and others) as an alternative to `systemd`. Manages services via `rc-service` and `rc-update`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The homelab has a Service Bringup SOP for deploying new services consistently. |
| **SSH** | Secure Shell — a cryptographic protocol for remote terminal access. `openssh` provides the server (`sshd`) and client. |
| **Syslog** | The system logging facility. The `syslog` daemon collects and stores log messages from the OS and applications. |
| **`!requiretty`** | A sudoers setting that allows sudo to work without an attached terminal, enabling use in scripts and remote automation tools like Ansible. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:06 PM EST.*
