# Phase 3: OpenSSH Hardening & Secure Backup Pipeline (RHEL 9)

## Executive Summary
Phase 3 hardens remote access to **`rhel-server01`** by disabling root and password-based SSH logins in favor of key-based authentication enforced via modular OpenSSH drop-in policies. Building on the user/group permissions established in Phase 1 and the isolated `10.10.10.0/24` internal network configured in Phase 2, this phase also implements and verifies a dual-tier encrypted backup pipeline using `tar`, `sha256sum`, and `rsync` over SSH.

---

## Architecture & Environment Specifications

| Component | Configuration / Path | Purpose |
| :--- | :--- | :--- |
| **Host Node** | `rhel-server01` (RHEL 9.2) | Primary server & simulated off-host backup target |
| **Internal Interface** | `ens224` (`10.10.10.10/24`) | Isolated internal management & backup transport subnet |
| **Backup Operator** | `alice` (primary group: `devops`) | Privileged `sudo` administrator & backup execution account |
| **Standard User** | `bob` (primary group: `developers`) | Unprivileged developer account validated with isolated key auth |
| **SSH Drop-In Config** | `/etc/ssh/sshd_config.d/10-hardening.conf` | Modular OpenSSH security baseline (avoids `.rpmnew` conflicts) |
| **Local Staging** | `/var/backups/local-staging/` | Temporary workspace for building `.tar.gz` archives & digests |
| **Remote Backup Target** | `alice@10.10.10.10:/var/backups/remote-sim/` | Simulated remote storage split into `archives/` and `mirror/` |
| **Source Application** | `/opt/corp-app/` | Sample production directory used to test differential mirroring |

---

## Prerequisites
* **Phase 1 Complete:** `alice` (`devops`) and `bob` (`developers`) accounts provisioned with `sudo` rules and directory ACLs/permissions.
* **Phase 2 Complete:** Static IP `10.10.10.10/24` active on `ens224` (`internal-net`).
* **Packages Installed:** `openssh-server`, `openssh-clients`, `tar`, `gzip`, `coreutils`, and `rsync`.

---

## Task 1: Key-Based Authentication & SELinux Enforcement

### 1. Generate Independent User Key Pairs
Each user generates a dedicated asymmetric key pair (`Ed25519` or `RSA`). Private keys are never shared across accounts to preserve auditability in `/var/log/secure`.

```bash
# Run individually as alice and bob
ssh-keygen -t ed25519 -C "$(whoami)@rhel-server01"
```

### 2. Provision Public Keys & Enforce Strict Modes
Before password authentication is disabled, `ssh-copy-id` can deploy keys; afterward, public keys are appended directly to `~/.ssh/authorized_keys` with strict ownership, file modes, and SELinux `ssh_home_t` contexts:

```bash
# Deploy public key (example for bob)
mkdir -p ~/.ssh
cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys

# Enforce OpenSSH StrictModes permissions and RHEL 9 SELinux labels
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
restorecon -Rv ~/.ssh
```

* **Validation:**
  ```bash
  ls -ldZ ~/.ssh ~/.ssh/authorized_keys
  ```
  *Expected:* `drwx------` (`700`) on `~/.ssh`, `-rw-------` (`600`) on `authorized_keys`, and `unconfined_u:object_r:ssh_home_t:s0` on both.

---

## Task 2: Modular OpenSSH Daemon Hardening

### 1. Create the Drop-In Policy
In RHEL 9, `/etc/ssh/sshd_config` includes `/etc/ssh/sshd_config.d/*.conf` at the top of the file using first-match-wins precedence. Placing custom directives in `10-hardening.conf` ensures deterministic enforcement and clean RPM upgrades:

```bash
sudo tee /etc/ssh/sshd_config.d/10-hardening.conf > /dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
EOF
```

### 2. Validate Configuration & Reload `sshd`
```bash
# Syntax check (zero output indicates valid syntax)
sudo sshd -t

# Apply changes without dropping active sessions
sudo systemctl reload sshd
```

### 3. Runtime & Negative Security Testing
```bash
# Confirm effective runtime configuration
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries'

# Positive test: key-based login succeeds for alice and bob
ssh alice@10.10.10.10 'hostname && id'
ssh bob@10.10.10.10 'hostname && id'

# Negative test: root login and password fallback are immediately rejected
ssh root@10.10.10.10
# Expected: root@10.10.10.10: Permission denied (publickey).
```

---

## Task 3: Compressed Archiving & Cryptographic Verification

### 1. Prepare Staging & Target Directories
```bash
sudo mkdir -p /var/backups/local-staging /var/backups/remote-sim/{archives,mirror} /opt/corp-app
sudo chown -R alice:devops /var/backups/local-staging /var/backups/remote-sim /opt/corp-app
sudo chmod -R 750 /var/backups/local-staging /var/backups/remote-sim
```

### 2. Build Timestamped `.tar.gz` Archive & SHA-256 Digest
Running as `alice`, critical SSH daemon policies are archived with `-p` (preserve permissions) and hashed immediately after creation:

```bash
# Package configuration files with an ISO-8601 timestamp
tar -czpvf /var/backups/local-staging/backup-$(date +%F_%H-%M-%S).tar.gz \
  /etc/ssh/sshd_config.d/

# Verify archive structure non-destructively
tar -ztvf /var/backups/local-staging/backup-*.tar.gz

# Generate and validate SHA-256 checksum
cd /var/backups/local-staging
sha256sum backup-*.tar.gz > checksum.sha256
sha256sum -c checksum.sha256
```

---

## Task 4: Encrypted Transfer & Differential Mirroring (`rsync`)

### 1. Immutable Point-in-Time Archive Push (`archives/`)
Staged archives and checksums are pushed over SSH across `10.10.10.10` **without** `--delete` so historical point-in-time snapshots accumulate safely:

```bash
rsync -avz /var/backups/local-staging/ \
  alice@10.10.10.10:/var/backups/remote-sim/archives/

# Confirm end-to-end data integrity on the destination
cd /var/backups/remote-sim/archives && sha256sum -c checksum.sha256
```

### 2. Differential 1:1 Application Mirroring (`mirror/`)
Live application files in `/opt/corp-app/` are synchronized to `mirror/` using `-a` (archive mode) and `--delete` so retired source files do not remain as stale clutter on the backup target.

```bash
# Populate sample application files
printf "port=8080\nenv=prod\n" > /opt/corp-app/app.conf
printf "db_host=10.10.10.20\n" > /opt/corp-app/db.conf
echo "temporary deploy note" > /opt/corp-app/notes.txt

# Initial full sync (trailing slash syncs directory contents directly into mirror/)
rsync -avz /opt/corp-app/ \
  alice@10.10.10.10:/var/backups/remote-sim/mirror/

# Simulate file modification and deletion
echo "log_level=info" >> /opt/corp-app/app.conf
rm /opt/corp-app/notes.txt

# Step A: Safe dry-run preview (-n) before applying deletions
rsync -avzn --delete /opt/corp-app/ \
  alice@10.10.10.10:/var/backups/remote-sim/mirror/

# Step B: Execute live differential sync
rsync -avz --delete /opt/corp-app/ \
  alice@10.10.10.10:/var/backups/remote-sim/mirror/
```

---

## Verification & Audit Matrix

| Test Case | Verification Command | Expected Outcome |
| :--- | :--- | :--- |
| **SSH Permissions & SELinux** | `ls -ldZ ~/.ssh ~/.ssh/authorized_keys` | `700` / `600` modes with `ssh_home_t` context |
| **Active `sshd` Directives** | `sudo sshd -T \| grep -E 'permitrootlogin\|passwordauthentication\|maxauthtries'` | `permitrootlogin no`, `passwordauthentication no`, `maxauthtries 3` |
| **Remote Archive Integrity** | `cd /var/backups/remote-sim/archives && sha256sum -c checksum.sha256` | `backup-*.tar.gz: OK` |
| **1:1 Mirror Parity** | `diff -rq /opt/corp-app /var/backups/remote-sim/mirror` | Zero output (exit code `0`) |
| **Sync Idempotency** | `rsync -avzn --delete /opt/corp-app/ alice@10.10.10.10:/var/backups/remote-sim/mirror/` | `0` files transferred or deleted |

---

## Troubleshooting Lessons Learned
* **Drop-In Precedence (`sshd_config.d`):** RHEL 9 evaluates `/etc/ssh/sshd_config.d/*.conf` before `/etc/ssh/sshd_config`. Always verify effective settings with `sshd -T` rather than relying solely on file inspection.
* **Silent SELinux Rejections:** Manually creating `~/.ssh/authorized_keys` as `root` can assign `admin_home_t` or `user_home_t`, causing `sshd` to drop connections with `Connection closed ... [preauth]`. Running `restorecon -Rv ~/.ssh` restores `ssh_home_t`.
* **Trailing Slash Semantics in `rsync`:** Including the trailing slash on the source (`/opt/corp-app/`) syncs the directory's *contents* into the target; omitting it creates a nested subdirectory (`mirror/corp-app/`).