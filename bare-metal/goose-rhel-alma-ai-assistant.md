# goose on RHEL 10 and AlmaLinux 10 — The AI Backend Gap

**Series:** Bare Metal Mastery — Part 35  
**Lab:** RHEL 10.3 (subscription) vs AlmaLinux 10.3

---

## The Core Difference

Both platforms install `goose` from EPEL at the exact same version.  
- **AlmaLinux 10.3:** EPEL `goose` only. Bring Your Own Model (BYOM).  
- **RHEL 10.3:** EPEL `goose` plus `goose-redhat` from Extensions (Red Hat Lightspeed backend).

---

## 1. Package Info (EPEL)

```bash
dnf info goose
Expected: Version: 1.45.0, Release: 2.el10_3, Repository: epel, Summary: Extensible AI agent client

2. Default State (Not Installed)

which goose
goose --version

Expected: no goose in (...) / -bash: goose: command not found on both platforms.

3. Identical Install on Both

sudo dnf install -y goose

Expected: goose-1.45.0-2.el10_3.x86_64 from epel (28 M download, 111 MiB installed).

Verify:

goose --version
which goose

Expected: 1.45.0 and /usr/bin/goose.

4. Command Tree

goose --help | head -30

Commands: configure, info, doctor, mcp, acp, serve, session, project, projects, run, recipe, skills, plugin, schedule, gateway, term, completion, review, help.

5. First Run (No Provider)

goose info | head -20
goose doctor 2>&1 | head -20

Expected: goose Version: 1.45.0, missing config/session/log paths marked (can create).
Error in red: No provider configured. Run 'goose configure' first.

6. The Alma Gap

dnf info goose-redhat

Expected (Alma): Error: No matching Packages to list
Alma does not carry goose-redhat. BYOM path uses EPEL goose with your own model.

7. The RHEL Advantage

sudo subscription-manager repos --enable=rhel-10-for-$(arch)-extensions-rpms
dnf info goose-redhat

Expected: Version: 1.1.0, Release: 1.el10_3, Repository: rhel-10-for-x86_64-extensions-rpms, Summary: A proxy API for RHEL command line assistant

8. Proxy Dependencies & Files

sudo dnf install -y goose-redhat
rpm -ql goose-redhat
rpm -q goose-redhat goose-proxy goose-proxy-selinux

Pulls goose-proxy and goose-proxy-selinux (4.9 M download, 20 M installed).
Files: /etc/profile.d/goose-init.sh, /usr/share/goose-redhat/config.yaml, /usr/share/goose-redhat/rhel_cla.json.
goose-redhat is configuration, not a binary.

Reference Card
EPEL goose: dnf info goose -> 1.45.0, repo epel, /usr/bin/goose

First run: goose --version, goose info, goose doctor, error No provider configured

RHEL only: enable rhel-10-for-x86_64-extensions-rpms, dnf info goose-redhat -> 1.1.0, pulls goose-proxy + goose-proxy-selinux

Files: /etc/profile.d/goose-init.sh, /usr/share/goose-redhat/config.yaml, /usr/share/goose-redhat/rhel_cla.json

Gap: Alma = EPEL + BYOM. RHEL = EPEL + Lightspeed backend.
