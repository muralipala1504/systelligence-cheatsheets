# Kdump Analysis — Catching the 3 AM Kernel Panic

How to configure, trigger, and analyze a kernel crash dump on AlmaLinux and RHEL, so you stop guessing why the server rebooted.

📺 Playlist: [Linux Troubleshooting Series](https://youtube.com/@SysTelligence)

---

## 1. The 3 AM Panic

- The server reboots unexpectedly.
- Uptime is minutes. The logs just stop.
- No OOM killer. No disk full. The kernel died.
- A kernel panic leaves no time to write to disk.
- Without kdump, you have zero evidence.

---

## 2. The Pre-Flight Checks

Before a crash, verify kdump is armed:

```bash
# 1. Check the service is active
systemctl status kdump

# 2. Check the crashkernel memory reservation
cat /proc/cmdline | grep -o 'crashkernel=[^ ]*'
# Example: crashkernel=1G-2G:192M,2G-64G:256M,64G-:512M

# 3. Check the rescue kernel is actually loaded
ls -lh /sys/kernel/kexec_crash_loaded

If any of these are missing, the trap is empty. The server will crash and capture nothing.

3. Triggering the Crash (Lab Only)
Warning: This instantly kills the kernel. Your SSH session will drop. Never do this on production. Use a test VM with a snapshot.

# Enable all sysrq functions (as root)
echo 1 > /proc/sys/kernel/sysrq

# Confirm it is set to 1
cat /proc/sys/kernel/sysrq

# Trigger the crash
echo c > /proc/sysrq-trigger

The machine panics, the rescue kernel captures the dump, and the server reboots.

4. The Rescue Kernel Boot
Look at the boot log of the crash kernel. It boots with stripped-down options to stay stable:

elfcorehdr=... — pointer to the crash memory

cgroup_disable=memory — turns off memory control

mce=off — turns off machine checks

nr_cpus=1 — restricts to a single CPU

It has one job: copy the server's memory to disk.

5. Where the Body Is Buried
After the reboot, the crash files are in /var/crash/:

sudo ls -lh /var/crash/*/

File	Size	What it is
kexec-dmesg.log	~141K	Rescue kernel boot log
vmcore-dmesg.txt	~145K	Kernel ring buffer (read this first)
vmcore	~119M+	Full memory dump (for the crash utility)
6. Reading the Panic
You do not need to open the giant binary file. Search the text file first:

sudo grep -i -E 'panic|call trace|RIP:|BUG' /var/crash/*/vmcore-dmesg.txt

Look for:

Kernel panic - not syncing: — the fatal error message

Call Trace: — the list of functions that led to the crash

The function at the top of the trace (e.g., a driver name) is your suspect.

7. The Production Trap
Kdump captures the entire contents of RAM.

A 32GB server creates a 32GB dump.

Default /var/crash partitions are often only 10GB.

The rescue kernel tries to write the dump, the disk fills up halfway, and the dump fails.

Rule: The crash directory must be larger than your RAM.

8. Networking the Dump
If local disk space is insufficient, send the dump over the network:

SSH / SCP

NFS mount

CIFS (Windows share)

This keeps the local disk clean and sends the heavy memory dump to centralized storage.

9. The sysrq Magic Keys
Key	Function
c	Crash (test kdump only)
b	Instant reboot
s	Force disk sync
u	Remount filesystems read-only
Warning: Only use c on a lab node.

10. The Post-Mortem Workflow
Unexpected reboot detected.

Check uptime. Check the logs.

Look in /var/crash/.

Grep vmcore-dmesg.txt for panic and call trace.

Identify the dying function.

Check recent kernel updates or hardware changes.

11. The Honest Workflow (What We Skipped)
We did not use the interactive crash utility.

It requires kernel-debuginfo, which matches the exact kernel version byte-for-byte.

That package is huge and can fill the drive.

The text file gives you 90% of the answer by naming the dying function.

Save the crash utility for deep memory analysis when needed.

12. Reference Card
Section	Entries
Pre-Flight	systemctl status kdump · ls /sys/kernel/kexec_crash_loaded · check crashkernel=
Trigger (Lab)	echo 1 > /proc/sys/kernel/sysrq · echo c > /proc/sysrq-trigger
Capture	/var/crash/ · vmcore-dmesg.txt · vmcore
Analyze	grep -i -E 'panic|call trace|RIP|BUG' vmcore-dmesg.txt
Warning	/var/crash must be larger than RAM · or use NFS/SSH dump
Disclaimer
This lab was run on AlmaLinux 9.9. The workflow and commands are identical on RHEL 9, Rocky, and Oracle Linux. The crash was deliberately forced using a magic key to demonstrate the workflow. A real panic will show a specific driver or memory function in the call trace. Always test your trap on a lab node you own.



