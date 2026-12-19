# Enterprise RHEL 9 Server Hardening, Networking & Operations Capstone

## Project Overview

This capstone project demonstrates end-to-end Linux systems administration on **Red Hat Enterprise Linux 9 (`rhel-server01`)**. Across four progressive phases, a baseline RHEL 9 installation is transformed into a hardened, network-segmented production node featuring role-based access control (RBAC), dual-NIC network isolation, key-only OpenSSH security, an automated two-tier backup pipeline, and delegated Apache web service operations.

---

## System & Network Architecture

| Layer | Component | Specification / Standard Path | Operational Role |
| :--- | :--- | :--- | :--- |
<<<<<<< HEAD
| **Operating System** | `rhel-server01` | Red Hat Enterprise Linux 9.x | Primary application, web, and backup host |
| **External Interface** | `ens160` | DHCP / NAT (`public` firewall zone) | Outbound package management (`dnf`) & external access |
| **Internal Interface** | `ens224` | `10.10.10.10/24` (`internal` firewall zone) | Isolated internal management, web, and backup transport |
| **Sysadmin Account** | `alice` | Primary group: `devops` | Full `sudo` administrator & backup pipeline operator |
| **Developer Account** | `bob` | Primary group: `developers` | Restricted developer with scoped `httpd` `sudo` privileges |
| **Auditor Account** | `charlie` | Primary group: `auditors` | Read-only auditing account |
| **SSH Drop-In Policy** | `10-hardening.conf` | `/etc/ssh/sshd_config.d/10-hardening.conf` | Disables root & password logins; enforces key-only auth |
| **Backup Automation** | `backup-pipeline.sh` | `/usr/local/sbin/backup-pipeline.sh` | Compressed `tar` + `sha256sum` + `rsync --delete` pipeline |
| **Backup Storage** | Staging & Target | `/var/backups/local-staging/` & `/var/backups/remote-sim/` | Immutable `.tar.gz` archives & 1:1 live directory mirror |
| **Application & Web** | `httpd` & App Dir | `/var/www/html/` & `/opt/corp-app/` | Internal Apache HTTP service & live app configuration root |
=======
| **Phase 1** | [Identity, RBAC & Collaborative Storage](./phase-01-rbac-permissions) | `useradd`, `groupadd`, `chage`, `chmod`/`chown` (SGID + Sticky Bit), `visudo` (`/etc/sudoers.d/`) | Completed |
| **Phase 2** | [Network Configuration & Host Resolution](./phase-02-networking) | `nmcli`, `hostnamectl`, `/etc/hosts`, `ip`, `ss` | Completed |
| **Phase 3** | [OpenSSH Hardening & Backup Pipeline](./phase-03-ssh-hardening&backup) | `ssh-keygen`, `/etc/ssh/sshd_config`, `tar`, `rsync` | Completed |
| **Phase 4** | Service Management, Process Tuning & Log Auditing | `dnf`, `systemctl`, `nice`/`renice`, `journalctl`, `grep`/`awk` | Planned |
>>>>>>> fe83baa23da19f7f7d4f5703d3d749ea2f5067c8

---

## Phase-by-Phase Implementation

### Phase 1: Identity Management, RBAC & File System Security
**Objective:** Establish multi-user accountability, least-privilege administrative delegation, and collaborative directory permissions.

* **User & Group Provisioning:** Created functional groups (`devops`, `developers`, `auditors`) and provisioned dedicated accounts (`alice`, `bob`, `charlie`) with enforced password aging and account policies.
* **Privilege Escalation (`sudoers`):** Configured modular drop-in rules under `/etc/sudoers.d/` (validated via `visudo -cf`) granting `devops` administrative rights while restricting non-admin accounts to explicitly permitted binaries.
* **Collaborative Directory Security:** Applied `SGID` (`chmod 2775`) and sticky bits (`chmod +t`) on shared team workspaces so newly created files inherit group ownership automatically while preventing cross-user file deletion.

---

### Phase 2: Network Configuration, Dual-NIC Segmentation & Name Resolution
**Objective:** Isolate internal server-to-server traffic from external networks using NetworkManager and deterministic host routing.

* **Dual-Interface Architecture:** Configured `ens160` for external connectivity and assigned a static IPv4 profile (`10.10.10.10/24`) to `ens224` (`internal-net`) via `nmcli` with persistent `autoconnect` behavior.
* **Local Name Resolution:** Mapped internal hostnames in `/etc/hosts` and validated local-first resolution precedence in `/etc/nsswitch.conf`.
* **Connectivity & Socket Diagnostics:** Verified interface states, routing tables (`ip route`), listening TCP/UDP sockets (`ss -tulnp`), and packet paths across the `10.10.10.0/24` subnet.

---

### Phase 3: OpenSSH Hardening & Two-Tier Encrypted Backup Pipeline
**Objective:** Eliminate password-based attack surfaces on SSH and build a verifiable, corruption-resistant backup workflow over the isolated internal subnet.

* **Key-Based Authentication & SELinux Labels:** Provisioned independent `Ed25519`/`RSA` key pairs per user, enforced `0700` (`~/.ssh`) and `0600` (`authorized_keys`) modes, and verified `ssh_home_t` SELinux contexts (`restorecon -Rv ~/.ssh`).
* **Modular `sshd` Hardening:** Deployed `/etc/ssh/sshd_config.d/10-hardening.conf` (`PermitRootLogin no`, `PasswordAuthentication no`, `PubkeyAuthentication yes`, `MaxAuthTries 3`), verified effective runtime parameters with `sshd -T`, and confirmed `Permission denied (publickey)` for root and keyless logins.
* **Cryptographic Archiving (`tar` + `sha256sum`):** Built timestamped, permission-preserving `.tar.gz` archives (`tar -czpf`) paired with SHA-256 digests (`sha256sum -c`) to guarantee end-to-end integrity.
* **Encrypted Transfer & Differential Mirroring (`rsync`):**
  * **Immutable Archives (`archives/`):** Pushed point-in-time `.tar.gz` snapshots over SSH across `10.10.10.10` without `--delete`.
  * **1:1 Live Mirror (`mirror/`):** Synchronized `/opt/corp-app/` using `rsync -avz --delete` (previewed safely with `--dry-run` / `-n`) and verified byte-for-byte parity with `diff -rq`.
* **System-Level Automation:** Built a production-grade Bash backup pipeline (`/usr/local/sbin/backup-pipeline.sh`) featuring `set -euo pipefail`, PID lockfile protection, structured logging, and `--dry-run` support.

---

### Phase 4: Web Service Deployment & Delegated `sudo` Control
**Objective:** Deploy a persistent internal web service and enforce least-privilege service management with full audit accountability.

* **Apache Deployment & SELinux Compliance:** Installed `httpd`, enabled boot persistence (`systemctl enable --now httpd`), and published a custom status page at `/var/www/html/index.html` with verified `0644` permissions and `httpd_sys_content_t` SELinux context.
* **Firewall Perimeter Control (`firewalld`):** Permanently allowed HTTP (`80/tcp`) on the active `firewalld` zone bound to `ens224`, reloaded the firewall, and confirmed `HTTP/1.1 200 OK` responses over `http://10.10.10.10`.
* **Scoped `sudo` Delegation & Verification:** Configured `/etc/sudoers.d/bob-httpd` (`0440`, `root:root`, validated via `visudo -cf`) granting `bob` permission to run `restart`, `reload`, and `status` exclusively on `httpd`.
* **Positive, Negative & Audit Testing:** Confirmed `bob` could restart `httpd` (verifying `MainPID` rotation), verified that attempting to restart `sshd` was denied, and confirmed both allowed and rejected actions were recorded in `/var/log/secure`.

---

## Master Verification Matrix

| Phase | Verification Focus | Validation Command | Expected Result |
| :--- | :--- | :--- | :--- |
| **Phase 1** | User groups & `sudo` rules | `id alice && sudo -l -U bob` | `devops` membership & scoped `httpd` rule only |
| **Phase 2** | Static internal IP & sockets | `ip -br addr show ens224 && ss -tulnp` | `10.10.10.10/24 UP` & bound daemons (`22`, `80`) |
| **Phase 3** | Effective `sshd` hardening | `sudo sshd -T \| grep -E 'permitrootlogin\|passwordauthentication'` | `no` for both directives |
| **Phase 3** | Backup integrity & 1:1 parity | `sha256sum -c *.sha256 && diff -rq /opt/corp-app /var/backups/remote-sim/mirror` | `<archive>: OK` and zero `diff` output (exit `0`) |
| **Phase 4** | Internal web & SELinux context | `curl -sI http://10.10.10.10 \| head -n 1 && ls -Z /var/www/html/index.html` | `HTTP/1.1 200 OK` & `httpd_sys_content_t` |
| **Phase 4** | Scoped `sudo` audit trail | `sudo grep "bob" /var/log/secure \| tail -n 5` | Logged `httpd` restarts & denied `sshd` attempt |

---

## Core Operational Principles Demonstrated

1. **Non-Destructive Modularity:** Leveraged `.d/` drop-in directories (`/etc/sudoers.d/`, `/etc/ssh/sshd_config.d/`) rather than modifying vendor-managed base files, preventing RPM upgrade conflicts.
2. **Defense in Depth:** Combined network segmentation (`10.10.10.0/24`), host firewall zones (`firewalld`), key-only SSH cryptography, SELinux mandatory access control (`Enforcing`), and least-privilege `sudo` boundaries.
3. **Verification-Driven Administration:** Every configuration change was paired with syntax checks (`sshd -t`, `visudo -cf`), dry-run simulations (`rsync -n`), cryptographic digests (`sha256sum`), and negative security testing.