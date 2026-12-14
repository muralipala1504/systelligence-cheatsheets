## 1. Identity - check the release first

```bash
cat /etc/os-release | head -3
```

RHEL 10.2: `NAME="Red Hat Enterprise Linux"`, `VERSION="10.2 (Coughlan)"`, `RELEASE_TYPE=stable`

Ubuntu 26.04.1: `PRETTY_NAME="Ubuntu 26.04.1 LTS"`, `NAME="Ubuntu"`, `VERSION="26.04.1 LTS (Resolute Raccoon)"`

`cat /etc/redhat-release` exists only on RHEL. Do not script against it on Ubuntu.

---

## 2. Packages

| Task | RHEL | Ubuntu |
|------|------|--------|
| Install | `sudo dnf install -y httpd` | `sudo apt install -y apache2` |
| Update all | `sudo dnf update -y` | `sudo apt update && sudo apt upgrade -y` |
| Search | `dnf search nginx` | `apt search nginx` |
| List installed | `rpm -qa` | `dpkg -l` |
| Remove | `sudo dnf remove httpd` | `sudo apt remove apache2` |
| Repo list | `dnf repolist` | `apt policy` |
| File owner | `rpm -qf /usr/sbin/httpd` | `dpkg -S /usr/sbin/apache2` |

The web server package is `httpd` on RHEL and `apache2` on Ubuntu.

Installing the package does not start it on either platform.

---

## 3. Services

```bash
systemctl status apache2 --no-pager      # Ubuntu
systemctl status httpd --no-pager        # RHEL
sudo systemctl enable --now apache2      # Ubuntu
sudo systemctl enable --now httpd        # RHEL
```

systemd is identical. The unit name is not. A copied `systemctl start httpd` fails on Ubuntu.

---

## 4. Firewall

RHEL, firewalld, active by default:

```bash
firewall-cmd --list-all
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
```

Ubuntu, ufw, **inactive by default**:

```bash
sudo ufw status verbose
sudo ufw allow 80/tcp
sudo ufw enable
```

`sudoufw status verbose` returning `Status: inactive` means every port is open.

Order matters: allow SSH first, then enable. Otherwise you lock yourself out.

---

## 5. Security module

| Task | RHEL (SELinux) | Ubuntu (AppArmor) |
|------|----------------|-------------------|
| Status | `sestatus` | `sudo aa-status` |
| Mode | `getenforce` | `enforce` / `complain` per profile |
| Disable | `sudo setenforce 0` | `sudo aa-complain <profile>` |
| Logs | `journalctl -t audit` | `journalctl -k` / `dmesg` |

Observed on a fresh Ubuntu 26.04: `186 profiles are loaded.`, `110 profiles are in enforce mode.`

Model difference: SELinux uses one targeted policy, AppArmor uses one profile per application.

---

## 6. Crypto policy

RHEL:

```bash
update-crypto-policies --show
sudo update-crypto-policies --set LEGACY
```

Ubuntu has no equivalent framework:

```
Command 'update-crypto-policies' not found, but can be installed with:
sudo apt install crypto-policies
```

Do not install that package expecting RHEL parity. Ubuntu sets crypto defaults in the libraries and application configuration.

---

## 7. Post quantum SSH - on by default on Ubuntu 26.04

```bash
sudo sshd -T | grep kexalgorithms
```

Output starts with `mlkem768x25519-sha256` (post quantum hybrid), followed by `sntrup761x25519-sha512` and classic methods.

No policy change and no config edit required. RHEL reaches the same place through `update-crypto-policies`.

---

## 8. Logs

| Item | RHEL | Ubuntu |
|------|------|--------|
| System log | `/var/log/messages` | `/var/log/syslog` |
| Auth log | `/var/log/secure` | `/var/log/auth.log` |
| Unit logs | `journalctl -u <unit>` | `journalctl -u <unit>` |
| Rotate | `logrotate` | `logrotate` |

On Ubuntu, `ls /var/log/messages` returns `No such file or directory`. Use `syslog` and the journal.

---

## 9. Subscriptions

RHEL:

```bash
sudo subscription-manager status
sudo dnf repolist
```

Ubuntu:

```bash
sudo pro status
sudo pro attach <token>
```

`pro status` lists services with `SERVICE  AVAILABLE  DESCRIPTION`, for example `esm-apps`, `esm-infra`, `livepatch`.

Base Ubuntu needs no subscription. `pro` covers extended security maintenance.

---

## 10. Repository layout

| RHEL | Ubuntu |
|------|--------|
| `/etc/yum.repos.d/*.repo` | `/etc/apt/sources.list.d/*.sources` |
| `redhat.repo`, `epel.repo`, `epel-testing.repo` | `ubuntu.sources`, vendor `.list` files |

Same job, different file and format. Verify with `dnf repolist` or `apt policy`, not by reading the directory.

---

## 11. One script that runs on both

```bash
#!/bin/bash
if grep -q "Ubuntu" /etc/os-release; then
  sudo apt update && sudo apt install -y apache2
else
  sudo dnf install -y httpd
fi
```

Detect the platform, then run the right tool. Never hardcode a package manager.

---

## 12. Quick reference

| Area | RHEL 10.2 | Ubuntu 26.04 |
|------|-----------|--------------|
| Package tool | `dnf` | `apt` |
| Web server | `httpd` | `apache2` |
| Firewall | `firewalld`, on | `ufw`, off |
| Security | SELinux, Enforcing | AppArmor, enforce |
| Crypto policy | `update-crypto-policies` | none, library defaults |
| PQC SSH | via policy | default on |
| Logs | `messages`, `secure` | `syslog`, `auth.log` |
| Support | `subscription-manager` | `pro` |
| Repos | `yum.repos.d` | `sources.list.d` |

---

*Questions? Drop them in the YouTube comments - I read every single one.*
