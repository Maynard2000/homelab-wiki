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
| System utilities | `bash`, `curl`, `git`, `sudo`, `openssl` |
| Disk/filesystem | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo rights. The `!requiretty` default is also set, allowing sudo from non-interactive sessions (e.g., Ansible over SSH).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—re-running it will converge the node to the declared state without side effects.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (CPU, RAM, network role).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure the init system.

Because this node runs OpenRC, service units are managed via OpenRC init scripts in `/etc/init.d/` rather than `systemd` unit files in `/etc/systemd/system/`. Any new service deployed here must include a compatible OpenRC script.

### Drift Monitoring

The node's status is tracked in the profile with three-state semantics:

| State | Value |
|---|---|
| Defined (intent) | active |
| Detected (reality) | active |
| Drift | none |

No drift is present, meaning the node's observed state matches the operator-authored intent exactly. The `loaded_models` list is empty, consistent with its role as a lightweight infrastructure node rather than an inference or compute target.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that lets the OS manage power events like sleep, shutdown, and thermal alerts. The `acpid` daemon listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on `musl libc` and `BusyBox`. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An automation tool that configures and manages servers using YAML-based playbooks over SSH. No agent software is needed on target nodes. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System. Translates human-readable domain names (e.g., `pihole.local`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **DNSMASQ** | A compact, combined DHCP and DNS forwarder. Ideal for small networks or homelabs where a full-featured DNS server would be overkill. |
| **Drift** | The difference between what the operator *intends* a node's state to be (defined) and what it *actually is* (detected). Zero drift means perfect alignment. |
| **Iptables** | A user-space program to configure the Linux kernel's packet filtering rules (firewall). Controls incoming/outgoing network traffic. |
| **NOPASSWD** | A sudoers directive that allows a user to run commands as root without entering a password. Used here for automation convenience. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd`, it manages services via scripts in `/etc/init.d/`. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process—in this case, the homelab's service bringup checklist. |
| **SSH / SSHD** | Secure Shell (protocol) and OpenSSH Daemon (server software). Provides encrypted remote terminal access to the node. |
| **Syslog** | The system logging facility on Linux. The `syslog` daemon collects and stores log messages from the OS and applications. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:57 PM EST.*
