# systemd 258 Upgrade Checks — Before You Upgrade

**Series:** RHEL 10 Mastery Series — Episode 16  
**Lab:** RHEL 10.3 and AlmaLinux 10.3 (systemd 257)

---

## The Rule

systemd 258 removes SysV init compatibility and cgroup v1.  
Run these three checks before upgrading. If all three pass, the server survives. If one fails, migrate first.

---

## 1. Check One — Old Startup Folder

```bash
ls /etc/init.d/ 2>&1
systemctl list-unit-files --type=service | grep -ci sysv

Expected clean output:

ls: cannot access '/etc/init.d/': No such file or directory
0
0 = no SysV unit files. Check passes.

If /etc/init.d/ exists with scripts, those scripts stop working on 258.

2. Check Two — Old Memory System (cgroup v1)


mount | grep cgroup
cat /proc/cmdline | grep -o 'systemd.unified_cgroup_hierarchy=[^ ]*'

Expected clean output:

cgroup2 on /sys/fs/cgroup type cgroup2 (rw,nosuid,nodev,noexec,relatime,seclabel,nsdelegate,memory_recursiveprot)

Empty second command = no v1 override in kernel command line.

Only cgroup2 mounted = clean.

Proof cgroup v2 only:

cat /proc/self/cgroup
cat /sys/fs/cgroup/cgroup.controllers

cat /proc/self/cgroup
cat /sys/fs/cgroup/cgroup.controllers

Expected: 0::/... (single unified hierarchy) and controllers list cpuset cpu io memory hugetlb pids rdma misc dmem.

3. Check Three — Version


systemctl --version | head -1

RHEL 10.3: systemd 257 (257-33.el10-g990eeb4)
Alma 10.3: systemd 257 (257-33.el10.alma.2-g6a45444)

257 is safe today.

258 is where the removal breaks services.

259 drops the last shims.

What 257 Still Carries


ls -la /usr/lib/systemd/system-generators/ | grep -i sysv
strings /usr/bin/systemctl | grep -i sysv | head -5

systemd-sysv-generator is present.

enable_sysv_units and SYSTEMCTL_SKIP_SYSV compat code present.

Present on 257, but not used when checks 1 and 2 are clean.

Legacy shims still answering on 257:

which runlevel telinit
runlevel
ls -la /dev/initctl

Expected: /usr/sbin/runlevel, /usr/sbin/telinit, N 3, /dev/initctl -> /run/initctl.

The Three Failures to Watch For
Old startup script present in /etc/init.d/ — service will not start on 258.

cgroup v1 mounted — workload will not see its memory.

Version already 258 with script still present — break happens now.

What systemd 258 Removes
Removed in 258	Removed in 259
systemd-sysv-generator	remaining SysV shims
enable_sysv_units	compat surface
runlevel, telinit, /dev/initctl	
cgroup v1 mount and systemd.unified_cgroup_hierarchy override	
legacy controller paths	
Targets Without Runlevels

systemctl is-enabled multi-user.target
systemctl list-units --type=target | grep -E 'runlevel|multi-user'

Expected: indirect, and multi-user.target loaded active active Multi-User System.
No runlevel unit file on 257. multi-user.target is reached through default.target.

The Ten-Second Audit Script

#!/bin/bash
echo "1. old startup folder:"
ls /etc/init.d/ 2>&1
echo "2. old memory system:"
mount | grep cgroup
echo "3. version:"
systemctl --version | head -1

Run on every server before upgrade. If all three pass, the server survives 258. If one fails, migrate before upgrading.

Reference Card
Check One: ls /etc/init.d/, systemctl list-unit-files --type=service | grep -ci sysv

Check Two: mount | grep cgroup, check systemd.unified_cgroup_hierarchy override is empty

Check Three: systemctl --version | head -1

Still present on 257: systemd-sysv-generator, enable_sysv_units, runlevel, telinit, /dev/initctl

Removed in 258: SysV init compat, cgroup v1, systemd-sysv-generator

Full drop in 259: last shims
