# The AI Agent Backdoor - Checking Your Server for Persistent SSH Access

How to detect a trojanized AI extension that plants a persistent SSH backdoor. Check keys, services, processes, and recent files on RHEL and Ubuntu.

📺 Playlist: [Linux Troubleshooting Series](https://youtube.com/@SysTelligence)

---

## 1. The Threat

- A trojanized AI extension was found planting persistent SSH backdoors on thousands of machines.
- It added an attacker key to `authorized_keys`.
- It created a systemd unit for survival.
- It opened a reverse tunnel.

**Rule:** You are running AI tools on your server. Check if you are owned.

---

## 2. The Permission Wall

```bash
cat /root/.ssh/authorized_keys
# Permission denied

ls -la /root/.ssh/
# Permission denied

Rule: A normal user cannot see root SSH keys. The attacker already owns root. Sudo is required.

3. The Running Services

systemctl list-units --type=service --state=running | head -20

RHEL/Alma: look for sshd.service.

Ubuntu: look for ssh.service (not sshd.service).

Rule: Look for unexpected services. A backdoor would sit right next to sshd.

4. The Systemd Unit Directory

ls -la /etc/systemd/system/

RHEL/Alma: standard symlinks and directories.

Ubuntu: includes snap mount units and snap services.

Rule: A persistent backdoor is often a systemd unit. Check for any service you did not install. On Ubuntu, check what a snap is running.

5. The Process List

ps aux | grep -E 'ssh|nc|socat' | grep -v grep

Normal: sshd listener and your own ssh session.

Warning: nc or socat is not normal.

Rule: The only SSH processes should be the normal listener and your session.

6. Recently Modified Files

find /etc/ssh /root/.ssh -mtime -7 -ls

Permission denied means you are not root.

Rule: If you cannot read the directories, you cannot prove you are clean.

7. The Detection Script

#!/bin/bash
echo "=== SSH authorized keys ==="
sudo cat /root/.ssh/authorized_keys
echo "=== Systemd units ==="
ls -la /etc/systemd/system/
echo "=== SSH processes ==="
ps aux | grep -E 'ssh|nc|socat' | grep -v grep
echo "=== Recently modified ==="
sudo find /etc/ssh /root/.ssh -mtime -7 -ls

Rule: Run this on every server. Sudo is required.

8. Reference Card
Section	Entries
The Threat	Trojanized AI extension · persistent SSH backdoor · systemd unit for survival · 5,000 machines
The SSH Check	cat /root/.ssh/authorized_keys · ls -la /root/.ssh/ · find /etc/ssh -mtime -7 -ls · permission denied means not root
The Services	systemctl list-units --type=service · ls -la /etc/systemd/system/ · RHEL uses sshd.service · Ubuntu uses ssh.service
The Processes	ps aux | grep -E 'ssh|nc|socat' · sshd listener is normal · nc or socat is not
The Audit	Run as root · check recent files · check snap units on Ubuntu · check authorized_keys for unknown keys
Disclaimer
Verified on RHEL 10.2, Alma 10.3, and Ubuntu 26.04.1. The lists were clean on our VMs. Nothing was installed. Always run your audit as root.


