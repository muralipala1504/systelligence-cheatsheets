# fapolicyd — Application Whitelisting Across RHEL, Alma, and Ubuntu

**Series:** RHEL 10 Mastery Series — Episode 17  
**Lab:** RHEL 10.3 | AlmaLinux 10.3 | Ubuntu 26.04  
**Core mechanism:** File Access Policy Daemon using kernel fanotify interface.

---

## Overview

fapolicyd is a Linux application whitelisting framework. It intercepts file access events via fanotify and decides allow or deny based on trust databases and policy rules.

- Available from RHEL 8+ onwards, CentOS Stream, AlmaLinux, Rocky Linux, Fedora.
- **Not installed by default** on RHEL 10.3, Alma 10.3, or Ubuntu 26.04.
- RHEL 10.3 / Alma 10.3 ship **fapolicyd 2.0.1-1.el10** (rpmdb + file trust).
- Ubuntu 26.04 ships **fapolicyd 1.3.6-1** from `universe` (debdb trust, built without rpm support; default rules fail with `user mock is unknown`).

---

## Install and Enable

### RHEL 10.3 / Alma 10.3
```bash
sudo dnf install -y fapolicyd
sudo systemctl enable --now fapolicyd
systemctl is-active fapolicyd

Pulls three packages:

fapolicyd 2.0.1-1.el10

rpm-plugin-fapolicyd

fapolicyd-selinux

Immediately after install, the service is disabled; preset: disabled and inactive (dead). Enable it manually.

Ubuntu 26.04

sudo apt-get update
sudo apt-get install -y fapolicyd
systemctl status fapolicyd

Candidate: 1.3.6-1 (universe). The packaged rules reference a non-existent user mock and fail to start (user mock is unknown, Subject is missing in line 7, status=1/FAILURE).

Config and Permissions
/etc/fapolicyd/ is drwxr-x--- root:fapolicyd — root or fapolicyd group only.

sudo ls -la /etc/fapolicyd/
sudo cat /etc/fapolicyd/fapolicyd.conf | grep -Ev '^#|^$'

Key RHEL 10.3 settings:

permissive = 0 (enforcing)

trust = rpmdb,file

integrity = none

watch_fs = ext2,ext3,ext4,tmpfs,xfs,vfat,iso9660,btrfs

uid = fapolicyd, gid = fapolicyd

Ubuntu 26.04 difference: trust = debdb.

Trust Database Lifecycle
Before first start, the LMDB database does not exist:

sudo fapolicyd-cli --check-trustdb
# No such file or directory
sudo fapolicyd-cli --dump-db
# mdb_env_open failed, error 2 No such file or directory

After systemctl enable --now fapolicyd:

fapolicyd-rpm-loader: Loaded files 20109

/var/lib/fapolicyd/data.mdb (~100M), lock.mdb, db.ver

--check-status: Permissive: false, Trust database entries: 20109, No problems found.

Inspect Rules


sudo fapolicyd-cli --list

Default RHEL 10.3 compiled rules (14 total) include:

allow perm=any uid=0 : dir=/var/tmp/

allow perm=any uid=0 trust=1 : all

allow perm=open exe=/usr/bin/rpm : all

allow perm=open exe=/usr/bin/python3.12 comm=dnf : all

deny_audit perm=any pattern=ld_so : all

deny_audit perm=any all : ftype=application/x-bad-elf

allow perm=execute all : trust=1

deny_audit perm=execute all : all

allow perm=open all : all

Block and Allow Proof
Block


sudo cp /usr/bin/true /usr/local/bin/rogue_true
sudo chmod +x /usr/local/bin/rogue_true
/usr/local/bin/rogue_true
# -bash: /usr/local/bin/rogue_true: Operation not permitted
# exit=126

Audit proof:

sudo ausearch -m fanotify -ts recent | tail -10
# type=FANOTIFY ... resp=2 fan_type=1 fan_info=D subj_trust=2 obj_trust=0

resp=2 = deny, obj_trust=0 = untrusted object.

Allow

printf '#!/bin/sh\necho allowed\n' | sudo tee /var/tmp/allowed.sh
sudo chmod +x /var/tmp/allowed.sh
/var/tmp/allowed.sh
# allowed
# exit=0

Reference Card
Install: sudo dnf install -y fapolicyd → sudo systemctl enable --now fapolicyd

Config: sudo cat /etc/fapolicyd/fapolicyd.conf (permissive = 0, trust = rpmdb,file)

Rules: sudo fapolicyd-cli --list

Status: sudo fapolicyd-cli --check-status

Trust DB: built on first start; 20,109 entries on RHEL 10.3

Block proof: Operation not permitted exit 126; ausearch shows resp=2, obj_trust=0

Ubuntu trap: 1.3.6-1 default rules fail with user mock is unknown

Rule: Install. Enable. Read rules. Build trust DB. Prove the block.
