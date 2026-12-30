# Cage the AI Agent - systemd, SELinux, and AppArmor

How to isolate an AI coding agent on Linux with three layers. Verified on RHEL 10.3, Alma 10.3, and Ubuntu 26.04.

📺 Playlist: [Linux Troubleshooting Series](https://youtube.com/@SysTelligence)

---

## 1. Three Layers, One Agent

- **Layer one:** execution allow-list (fapolicyd)
- **Layer two:** systemd cage
- **Layer three:** mandatory policy (SELinux or AppArmor)

**Rule:** No single layer is enough. Each catches a different failure.

---

## 2. The Agent Is the Untrusted Process

- It can read files, run commands, and reach the network.
- By default, it runs with the same power as the shell you launched it from.
- **Rule:** The threat is not a remote exploit. It is the tool you installed on purpose.

---

## 3. Layer One — The Allow-List (fapolicyd)

- Controls which binaries can execute at all.
- An unapproved tool is stopped before it runs.
- **Note:** Covered in detail in the earlier fapolicyd episode. Here it is one layer of the stack.

---

## 4. Layer Two — The RHEL/Alma Baseline

```bash
getenforce
# Enforcing

sestatus | head -5
# SELinux status: enabled
# Loaded policy name: targeted
# Current mode: enforcing

systemd-analyze security sshd.service --no-pager | tail -3
# → Overall exposure level for sshd.service: 9.6 UNSAFE

Rule: RHEL and Alma: SELinux enforcing, systemd baseline 9.6 UNSAFE.

5. The Ubuntu Baseline Is Different

cat /etc/os-release | head -2
# PRETTY_NAME="Ubuntu 26.04.1 LTS"
# NAME="Ubuntu"

systemd-analyze security ssh.service --no-pager | tail -3
# → Overall exposure level for ssh.service: 7.6 EXPOSED

Rule: Same analyzer, different unit. Ubuntu ships a partially hardened unit. RHEL and Alma do not.

6. The Cage Settings
Create /etc/systemd/system/sshd.service.d/override.conf:

[Service]
ProtectSystem=strict
PrivateTmp=yes
NoNewPrivileges=yes
ProtectHome=read-only
PrivateDevices=yes
RestrictNamespaces=yes

Rule: The cage is portable across RHEL, Alma, and Ubuntu.

7. The Re-Score on RHEL and Alma

systemd-analyze security sshd.service --no-pager | tail -3
# → Overall exposure level for sshd.service: 7.4 MEDIUM

Rule: 9.6 drops to 7.4. The same result on RHEL 10.3 and Alma 10.3.

8. Layer Three — SELinux (RHEL and Alma)

getsebool -a | grep -E 'httpd|container|virt' | head -10
# container_can_execstack --> off
# container_use_devices --> off
# container_use_dri_devices --> on

Rule: SELinux is the kernel-level mandatory layer. The booleans decide what a confined process can touch.

9. The SELinux Policy Modules

sudo semodule -l | head -10
# abrt
# accountsd
# acct
# afs
# afterburn
# aide
# alsa
# amanda
# anaconda
# antivirus

Rule: Each line is a loaded policy module. The list is identical on RHEL and Alma.

10. Layer Three — AppArmor (Ubuntu)

sudo aa-status | head -20
# apparmor module is loaded.
# 186 profiles are loaded.
# 110 profiles are in enforce mode.

Rule: Ubuntu uses AppArmor. The mandatory layer is there. It is just a different engine.

11. The Cross-Platform Trap

getenforce
# Command 'getenforce' not found
# sudo apt install selinux-utils

Rule: The SELinux tool does not exist on Ubuntu. The systemd cage is the portable layer. The mandatory policy is not.

12. Reference Card
Section	Entries
The three layers	Execution allow-list · systemd cage · mandatory policy · no single layer is enough
The cage settings	ProtectSystem=strict · PrivateTmp=yes · NoNewPrivileges=yes · ProtectHome=read-only · PrivateDevices=yes · RestrictNamespaces=yes
RHEL and Alma	getenforce Enforcing · sestatus targeted · sshd.service 9.6 UNSAFE · drop-in 7.4 MEDIUM
Ubuntu 26.04	AppArmor 186 profiles · 110 in enforce · ssh.service 7.6 EXPOSED · getenforce not found
The rule	systemd cage is portable · mandatory policy is not · SELinux on RHEL and Alma · AppArmor on Ubuntu
Disclaimer
Verified on RHEL 10.3, Alma 10.3, and Ubuntu 26.04.1. The numbers came from the analyzer on the live machines. Always verify on your own node before you cage a production service.


