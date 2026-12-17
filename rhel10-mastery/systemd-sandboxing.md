# Systemd Security Sandboxing - Caging the Service on RHEL, Alma, and Ubuntu

How to measure a service's exposure with `systemd-analyze security`, then reduce it with a drop-in override. Verified on RHEL 10.3, Alma 10.3, and Ubuntu 26.04.

📺 Playlist: [RHEL 10 Mastery Series](https://youtube.com/@SysTelligence)

---

## 1. The Baseline Score

```bash
systemd-analyze security sshd.service --no-pager | tail -3
# → Overall exposure level for sshd.service: 9.6 UNSAFE 😨

RHEL 10.3: sshd.service → 9.6 UNSAFE

Alma 10.3: sshd.service → 9.6 UNSAFE

Ubuntu 26.04: ssh.service → 9.6 UNSAFE

Rule: The default exposure score is identical on all three platforms.

2. The Analyzer Exists Everywhere

systemctl --version | head -2
# RHEL/Alma: systemd 257
# Ubuntu: systemd 259

which systemd-analyze
# /usr/bin/systemd-analyze

Rule: The security analyzer ships with systemd on all three platforms.

3. The Exposure List

systemd-analyze security sshd.service --no-pager | head -40

✗ = setting not applied (exposure)

✓ = setting already applied

Highest exposure row: User=/DynamicUser= at 0.4

4. The Current Settings

systemctl show sshd.service -p ProtectSystem -p PrivateTmp -p NoNewPrivileges -p DynamicUser
# DynamicUser=no
# PrivateTmp=no
# ProtectSystem=no
# NoNewPrivileges=no

Rule: The four core sandbox settings are all off by default. That is why the score is 9.6.

5. The Vendor Unit Path

systemctl cat sshd.service | head -20
# /usr/lib/systemd/system/sshd.service

Rule: Do not edit the vendor unit. Put the override in /etc/systemd/system/sshd.service.d/.

6. The Drop-In Directory

ls -la /etc/systemd/system/sshd.service.d/
# No such file or directory

Rule: There is no drop-in directory by default. Nothing has been hardened yet.

7. The Drop-In Override
Create /etc/systemd/system/sshd.service.d/override.conf:

[Service]
ProtectSystem=strict
PrivateTmp=yes
NoNewPrivileges=yes
ProtectHome=read-only
PrivateDevices=yes
RestrictNamespaces=yes

8. Reload and Restart

sudo systemctl daemon-reload
sudo systemctl restart sshd
systemctl is-active sshd
# active

Rule: Always verify the service is alive before you close your session. Open a second SSH session to confirm login still works.

9. The Re-Score

systemd-analyze security sshd.service --no-pager | tail -3
# → Overall exposure level for sshd.service: 7.4 MEDIUM 😐

RHEL 10.3: 7.4 MEDIUM

Alma 10.3: 7.4 MEDIUM

Ubuntu 26.04 (ssh.service): 7.4 MEDIUM

Rule: The score drops from 9.6 to 7.4 on all three platforms.

10. The Applied Settings

systemctl show sshd.service -p ProtectSystem -p PrivateTmp -p NoNewPrivileges -p ProtectHome -p PrivateDevices -p RestrictNamespaces
# PrivateTmp=yes
# PrivateDevices=yes
# ProtectHome=read-only
# ProtectSystem=strict
# NoNewPrivileges=yes
# RestrictNamespaces=yes

Rule: The analyzer confirms the settings are applied. This is the proof the drop-in took effect.

11. What Is Left

systemd-analyze security sshd.service --no-pager | grep -E '✗' | sort -k4 -rn | head -8

Top remaining exposure: User=/DynamicUser= at 0.4

Next rows: SystemCallFilter=~@swap, ~@resources, ~@reboot, ~@raw-io, ~@privileged at 0.2 each

Rule: The score is 7.4, not zero. The remaining exposure is the root user and the unfiltered system calls. Those require deeper changes.

12. Reference Card
Section	Entries
The Analyzer	systemd-analyze security SERVICE · RHEL/Alma sshd.service · Ubuntu ssh.service · baseline 9.6 UNSAFE
The Settings	ProtectSystem=strict · PrivateTmp=yes · NoNewPrivileges=yes · ProtectHome=read-only · PrivateDevices=yes · RestrictNamespaces=yes
The Drop-In	/etc/systemd/system/sshd.service.d/override.conf · [Service] section · systemctl daemon-reload · systemctl restart sshd · systemctl is-active sshd
The Result	9.6 to 7.4 MEDIUM · same on RHEL, Alma, Ubuntu · remaining exposure User=/DynamicUser= · remaining exposure SystemCallFilter
The Caution	snapshot the VM first · use ProtectHome=read-only · open a second SSH session · verify the service is active
Disclaimer
Verified on RHEL 10.3, Alma 10.3, and Ubuntu 26.04.1. The same score on all three. Snapshot the VM first. Use ProtectHome=read-only in the lab. Always verify the service is active before you close your session.
