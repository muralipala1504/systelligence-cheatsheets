# Cgroups v2 and systemd-oomd Tuning — Kernel OOM vs systemd-oomd

**Series:** Linux Troubleshooting Series — Episode 29  
**Lab:** RHEL 10.3 (read-only inspection, no intentional kill)

---

## Two OOM Killers

- **Kernel OOM Killer:** fires when physical RAM + swap are exhausted. Kills a single process. Logs to `dmesg`.
- **systemd-oomd:** fires when PSI memory pressure exceeds threshold. Kills a whole cgroup. Logs to `oomctl` and `journalctl`.

---

## 1. Install and Enable systemd-oomd

```bash
sudo dnf install -y systemd-oomd
sudo systemctl enable --now systemd-oomd

Not present in RHEL 10.3 minimal. Ships as separate BaseOS package. Disabled by default on server profile.

2. Enable Pressure Stall Information (PSI)

sudo grubby --update-kernel=ALL --args="psi=1"
sudo reboot
cat /proc/pressure/memory

Expected:

some avg10=0.00 avg60=0.00 avg300=0.00 total=1
full avg10=0.00 avg60=0.00 avg300=0.00 total=1

No /proc/pressure/memory means PSI is off.

3. Verify Service Running

systemctl status systemd-oomd

Expected: active (running), enabled, TriggeredBy: systemd-oomd.socket, Main PID: 983, memory 2.3M, cgroup /system.slice/systemd-oomd.service.

4. No oomd.conf By Default

cat /etc/systemd/oomd.conf
rpm -ql systemd-oomd | grep conf

Expected: No such file or directory for /etc/systemd/oomd.conf. Compiled defaults live in the binary; only drop-in dir exists. Create /etc/systemd/oomd.conf only to override.

5. Read Live Policy

oomctl

Expected:

Dry Run: no
Swap Used Limit: 90.00%
Default Memory Pressure Limit: 60.00%
Default Memory Pressure Duration: 20s

6. Monitored Slices

oomctl | grep -A6 MonitoredCGroups

Default watched slices:

/system.slice — Limit 80.00%, Duration 20s, Usage 240.1M

/user.slice/user-1000.slice/user@1000.service/app.slice — Usage 492K

7. Per-cgroup Pressure and Events

cat /sys/fs/cgroup/system.slice/memory.pressure
cat /sys/fs/cgroup/system.slice/memory.events

Expected: some and full lines all zero, events low 0, high 0, max 0, oom 0, oom_kill 0.

Note: literal /sys/fs/cgroup/.../memory.pressure does not exist — use real slice path.

8. Logs

journalctl -u systemd-oomd
sudo dmesg -T | grep -i oom

Expected: start lines only (no kill events in a read-only lab). Kernel OOM kills appear in dmesg as Out of memory: Killed process; oomd kills appear in journalctl.

Reference Card
Install: sudo dnf install systemd-oomd → systemctl enable --now systemd-oomd

Enable PSI: grubby --update-kernel=ALL --args="psi=1" → reboot → cat /proc/pressure/memory

Verify: systemctl status systemd-oomd

Read policy: oomctl → swap 90%, pressure 60%, duration 20s

Watch slices: oomctl | grep -A6 MonitoredCGroups

Per-cgroup: /sys/fs/cgroup/system.slice/memory.pressure, memory.events

Logs: journalctl -u systemd-oomd, sudo dmesg -T | grep -i oom

Rule: No /etc/systemd/oomd.conf by default. Kernel OOM at exhaustion; oomd at pressure.
