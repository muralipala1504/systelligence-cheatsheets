# The Time Drift Trap - Why Authentication Fails

How to troubleshoot clock skew and time drift on RHEL 10 and AlmaLinux 10, why a few minutes breaks everything, and how to force a sync.

📺 Playlist: [Linux Troubleshooting Series](https://youtube.com/@SysTelligence)

---

## 1. The Symptoms

- Kerberos authentication fails with `Clock skew too great`.
- TLS handshakes fail with certificate errors.
- Database replication stops.
- The OS is healthy, but the time is wrong.

**Rule:** A few minutes of drift isolates the server from the secure world.

---

## 2. The Disconnect

```bash
date

Compare the server time to the real world time. If it is minutes off, you have drift.

timedatectl

Look for System clock synchronized: no.
The OS knows it is out of sync, but it will not fix it without a working daemon.

3. The Service Check

systemctl status chronyd

Look for Active: inactive (dead).
The time daemon is not running. The hardware clock is drifting freely.

4. The Tracking Check

chronyc tracking

If the daemon is dead, this will fail with 506 Cannot talk to daemon.
You cannot check tracking if the service is not running.

5. The Port Check (The Grep Trap)

sudo ss -tulpn | grep 123

Warning: The pattern 123 might match the PID of another process (like sshd).
Look specifically for UDP port 123.
If it is not there, NTP is not listening.

6. The Firewall Check

sudo firewall-cmd --list-all

Look for ntp in the services list or 123/udp in the ports list.
If they are missing, the firewall is blocking time synchronization.

7. The Fix (Start the Service)

sudo systemctl start chronyd
sudo systemctl enable chronyd

Start the daemon and ensure it starts on boot.

8. Open the Firewall

sudo firewall-cmd --permanent --add-service=ntp
sudo firewall-cmd --reload

Allow NTP traffic through the firewall.

9. Force the Sync (Step, Don't Slew)

sudo chronyc makestep

Rule: Slewing adjusts the clock slowly over hours. Stepping jumps to the correct time immediately.
Use makestep to fix a broken clock fast.

10. The Verification
timedatectl

Look for System clock synchronized: yes.
Note: It takes a minute or two to poll the server and update the state. Do not panic if it still says no immediately after restarting.

11. Reference Card
Section	Commands
Symptoms	Clock skew errors, Kerberos failures, TLS failures, replication lag
Diagnostics	date · timedatectl · chronyc tracking · ss -tulpn | grep 123
Service Fix	systemctl start chronyd · systemctl enable chronyd
Firewall Fix	firewall-cmd --permanent --add-service=ntp · firewall-cmd --reload
Audit	timedatectl (check synchronized) · chronyc makestep (force sync)
Disclaimer
Verified on RHEL 10.3 and AlmaLinux 10.3. The time drift in the lab was real. The Alma log showed a jump of over two hours. Always verify your time daemon is running before you blame the network.


