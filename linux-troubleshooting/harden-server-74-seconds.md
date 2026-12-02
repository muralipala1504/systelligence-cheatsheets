# Harden a Fresh Server - The 74-Second Attack

How to lock down a RHEL 10 server before automated bots find it, and how to avoid the modern Fail2ban traps.

📺 Playlist: [Linux Troubleshooting Series](https://youtube.com/@SysTelligence)

---

## 1. The 74-Second Attack

- Automated bots scan the entire IPv4 space constantly.
- A fresh server is found and attacked in seconds.
- **Rule:** Never leave a fresh server exposed on port 22 without a firewall or Fail2ban.

---

## 2. The Default Door

```bash
# Check listening ports
sudo ss -tulpn | grep LISTEN

# Check firewall state
sudo firewall-cmd --list-all

Default: RHEL 10 listens on port 22 and the firewall allows the ssh service.

3. Closing the Front Door

sudo firewall-cmd --permanent --remove-service=ssh
sudo firewall-cmd --permanent --add-port=2222/tcp
sudo firewall-cmd --reload

Rule: Move SSH to a high, non-standard port.

4. The SSH Config Trap

sudo grep -E '^#?PermitRootLogin|^#?PasswordAuthentication|^#?Port' /etc/ssh/sshd_config

The defaults are commented out. You must uncomment them and change:

PermitRootLogin no

PasswordAuthentication no

5. The Missing Jail (RHEL 10 Gotcha)
Installing fail2ban is not enough on RHEL 10.x

sudo fail2ban-client status sshd
# Output: Sorry but the jail 'sshd' does not exist

6. The Fix
You must create the custom config file.

sudo tee /etc/fail2ban/jail.local << 'EOF'
[sshd]
enabled = true
port = ssh
logpath = %(sshd_log)s
backend = systemd
EOF
sudo systemctl restart fail2ban

Rule: You must use the systemd backend, or Fail2ban will not see the logs.

7. The Ignoreself Trap
Fail2ban ignores 127.0.0.1 by default.
If you test on localhost, the log will say: Ignore 127.0.0.1 by ignoreself rule.
Fix: Add a dummy IP to the loopback to test the ban.

sudo ip addr add 10.0.0.99/32 dev lo
for i in {1..6}; do sshpass -p "WrongPassword" ssh -o StrictHostKeyChecking=no baduser@10.0.0.99; done

8. The Ban

sudo fail2ban-client status sshd

Output: Currently banned: 1, Banned IP list: 10.0.0.99.

sudo tail -n 10 /var/log/fail2ban.log

	Output: NOTICE [sshd] Ban 10.0.0.99.

9. Reference Card
Section	Commands
The Firewall	firewall-cmd --permanent --remove-service=ssh · --add-port=2222/tcp · --reload
SSH Config	Port 2222 · PermitRootLogin no · PasswordAuthentication no
Jail Config	/etc/fail2ban/jail.local with enabled = true and backend = systemd
The Audit	ss -tulpn | grep LISTEN
The Warning	Fail2ban ignores localhost. Test with a dummy IP.
Disclaimer
Verified on RHEL 10.3. Commands are the same across the Red Hat family. Always test your trap on a lab node you own before you trust it on production.


