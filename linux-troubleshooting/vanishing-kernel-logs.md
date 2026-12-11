# The Vanishing Kernel Logs - When dmesg Loses the Crash

How to prevent the kernel ring buffer from overwriting your crash evidence, and how to make journald persistent on RHEL 10 and AlmaLinux 10.

📺 Playlist: [Linux Troubleshooting Series](https://youtube.com/@SysTelligence)

---

## 1. The Problem

- The Linux kernel uses a fixed-size ring buffer to store logs in memory.
- When it fills up, the oldest messages are destroyed to make room for new ones.
- If a disk error or bad driver floods the buffer, your crash log is overwritten in seconds.

**Rule:** You cannot investigate what you cannot see.

---

## 2. The Default Buffer

```bash
sudo dmesg | wc -l

A fresh boot typically stores around 1500 lines.

Once the buffer is full, new messages push out the old ones.

3. The Overflow Proof

# Generate a flood of messages
for i in {1..5000}; do echo "Fake kernel error test line $i" | sudo tee /dev/kmsg > /dev/null; done

# Check the beginning of the log
sudo dmesg | head -n 5

# Check the end of the log
sudo dmesg | tail -n 5

4. The RAM Trap
By default, journald stores logs in RAM (/run/log/journal).

When the server reboots, the evidence is wiped.

ls -ld /var/log/journal
# Output: No persistent journal directory found.

grep -E '^#?Storage=' /etc/systemd/journald.conf
# Output: grep: /etc/systemd/journald.conf: No such file or directory

5. The Fix (Enable Persistence)

# 1. Create the persistent directory
sudo mkdir -p /var/log/journal

# 2. Enable persistent storage in the config
sudo sed -i 's/^#Storage=auto/Storage=persistent/' /etc/systemd/journald.conf

# 3. Restart the daemon
sudo systemctl restart systemd-journald

# 4. Verify the logs are on disk
sudo ls -lh /var/log/journal/

6. The Audit

journalctl --list-boots

Lists previous boots with timestamps.

Allows you to read the kernel logs from before a crash.

7. The Remote Logging Trap
If the server hardware is destroyed, local logs are gone.

Rule: Send logs to a remote syslog server so they survive a disk failure.

8. Reference Card
Section	Commands
The Problem	Kernel ring buffer is a fixed-size loop. Old logs are overwritten.
The Proof	sudo dmesg | wc -l · sudo dmesg | tail -n 5
The Fix	sudo mkdir -p /var/log/journal · Edit journald.conf (set Storage=persistent)
The Audit	journalctl --list-boots
The Remote Trap	Send logs to a central server so they survive a disk failure
Disclaimer
Verified on AlmaLinux 10.3. The configuration files can vary between minimal installs and full desktop installs. Always verify your own journal configuration before you trust it for compliance.


