# AlmaLinux 10.3 Divergence - The Clone Is No Longer a Clone

How AlmaLinux 10.3 differs from RHEL 10.3. Btrfs, CRB, restored hardware drivers, and what stayed the same. Verified on both VMs.

📺 Playlist: [Bare Metal Mastery Series](https://youtube.com/@SysTelligence)

---

## 1. The Clone Is No Longer a Clone

- AlmaLinux was a 1:1 RHEL clone.
- In 10.3, it is still ABI compatible.
- It is no longer feature identical.

**Rule:** ABI compatibility is preserved. Feature parity is not.

---

## 2. The Btrfs Difference

| Platform | `modinfo btrfs` | `which mkfs.btrfs` |
|---|---|---|
| RHEL 10.3 | `Module btrfs not found` | `no mkfs.btrfs` |
| Alma 10.3 | `btrfs.ko.xz` present | `/usr/sbin/mkfs.btrfs` |

**Rule:** RHEL dropped Btrfs in version 8. AlmaLinux restored it.

---

## 3. The CRB Repository

```bash
dnf repolist | grep -i crb

RHEL 10.3: empty output (no CRB repo)

Alma 10.3: crb AlmaLinux 10 - CRB (enabled by default)

Rule: AlmaLinux enables CRB by default. Extra packages are available out of the box.

4. The Old Hardware Driver
Platform	modinfo mlx4_core
RHEL 10.3	Module mlx4_core not found
Alma 10.3	mlx4_core.ko.xz, version 4.0-0
Rule: Older Mellanox ConnectX-3 hardware still works on Alma. RHEL dropped the driver.

5. What Is the Same (bootc)

dnf info bootc | grep -E 'Name|Version|Repository'

RHEL 10.3: bootc 1.17.1 in rhel-10-for-x86_64-appstream-rpms

Alma 10.3: bootc 1.17.1 in appstream

Rule: Image mode is a shared capability, not an Alma-only feature.

6. What Is the Same (Podman)

podman --version

RHEL 10.3: podman version 6.1.4

Alma 10.3: podman version 6.1.4

Rule: The container runtime is identical. The difference is in the OS, not the containers.

7. What Is the Same (x86-64-v2)

/lib64/ld-linux-x86-64.so.2 --help | grep supported

Both platforms show x86-64-v3 (supported) and x86-64-v2 (supported).

Rule: Both support v2 and v3. This is not a differentiator.

8. The Comparison Table
Feature	RHEL 10.3	Alma 10.3
Btrfs	Not found	Module + mkfs present
CRB repo	Not enabled	Enabled by default
Mellanox mlx4	Not found	Module 4.0-0 present
bootc	1.17.1	1.17.1
Podman	6.1.4	6.1.4
x86-64-v2	Supported	Supported
Rule: Three differences, three identicals.

9. The ModSecurity Claim

dnf info mod_security | grep -E 'Name|Version|Repository'
# Name: mod_security
# Version: 2.9.14
# Repository: appstream

Rule: The engine is 2.9.14. The rule set is OWASP CRS 4. Do not confuse the engine version with the rule set version.

10. The One Thing That Did Not Change

cat /boot/config-$(uname -r) | grep -i frame | grep -i unwinder
# CONFIG_UNWINDER_FRAME_POINTER is not set

Rule: Frame pointers are not enabled on this kernel. The claim that Alma re-enabled them is not true on this build. Check before you repeat a release note.

11. The Decision
Choose RHEL 10.3 if	Choose Alma 10.3 if
You need bug-for-bug parity with certified ISVs	You need ABI compatibility without a subscription
You need vendor support and the Red Hat ecosystem	You need Btrfs or restored old hardware drivers
You do not need Btrfs or old Mellanox drivers	You want CRB enabled out of the box
Rule: ABI compatibility is preserved. Feature parity is not. Decide by what you actually need.

12. Reference Card
Section	Entries
Btrfs	RHEL not found · Alma module present · mkfs.btrfs present · RHEL dropped it in version 8
CRB and drivers	RHEL no CRB · Alma CRB enabled · RHEL mlx4 not found · Alma mlx4 4.0-0
Same on both	bootc 1.17.1 · Podman 6.1.4 · x86-64-v2 supported · x86-64-v3 supported
Verify	modinfo btrfs · which mkfs.btrfs · dnf repolist | grep crb · modinfo mlx4_core
The rule	ABI compatibility preserved · feature parity not · check the release notes · verify on your own VM
Disclaimer
Verified on RHEL 10.3 and AlmaLinux 10.3. ABI compatibility is preserved. Feature parity is not. Always verify on your own VM before you change a production platform.
