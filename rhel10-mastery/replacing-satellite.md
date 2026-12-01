# Replacing Red Hat Satellite — Open Source Patch Management

How to audit patches, stage content, and roll back safely using standard Linux tools, without paying for the Satellite suite.

📺 Playlist: [RHEL 10 Mastery Series](https://youtube.com/@SysTelligence)

---

## 1. The Satellite Bill

- The subscription is steep, but the hidden cost is the servers, storage, and staff time to run it.
- Most shops use only two features: **Patch management** and **Content staging**.
- **Rule:** Compare your own quote against what you actually use. Pricing is not public.

---

## 2. What Satellite Actually Does

| Feature | Purpose |
|---|---|
| Patch management | Downloads and applies updates |
| Content staging | Moves packages dev → stage → prod |
| Provisioning | Installs the OS over the network (PXE) |
| Reporting | Errata, compliance, and audit trails |

---

## 3. The Lineages (Two Families, Not One)

| Family | Tools | Lineage |
|---|---|---|
| **Red Hat** | Foreman + Katello | Foreman is the core. Katello is a plug-in for content. This forms Satellite 6+. |
| **SUSE** | Uyuni | Built from Spacewalk, which Red Hat abandoned. Forked by SUSE in 2018. |

**Rule:** Foreman and Uyuni do not share code. Uyuni 2026.04 adds full RHEL 10 support. Check support matrices.

---

## 4. Content Staging (Without Satellite)

Satellite calls this "lifecycle environments" and "content views". You can do it with plain Linux:

**Step 1 — Build the repo (dev):**
```bash
sudo dnf install -y createrepo_c
dnf download --resolve --destdir dev htop
createrepo_c dev

(Note: --resolve pulls dependencies, ensuring the repo is complete).

Step 2 — Promote to staging (hard link):

cp -al dev stage
ls -li dev/*.rpm stage/*.rpm

Rule: Look at the inode. The dev and stage files share the same inode. Promotion costs zero disk space.

5. The Patch Audit
Check what needs updating:

sudo dnf updateinfo summary
sudo dnf updateinfo list --security --available | head -8

Watch out for:

Mixed sources: Your audit will show Red Hat advisories (RHSA) next to Fedora EPEL advisories (FEDORA-EPEL).

Stale boxes: Always check dnf history list. A box that hasn't run a full update in 26 days is a risk.

6. Provisioning Reality
Foreman provisions natively using PXE, DHCP, TFTP, and Kickstart.

Rule: Provisioning is not a reason to keep paying for Satellite. The open source core handles it.

7. The Reporting Gap (The Honest Cost)
Before you leave Satellite, test these reports in the replacement:

Errata applicability per host

Compliance scan results

Subscription and entitlement usage

Patch history and audit trail

Scheduled report delivery

Warning: Do not assume parity. The migration usually fails on the audit trail, not the patching.

8. The Migration Path
Stand up the new server: Uyuni, or Foreman with Katello.

Sync whole repositories: If you build a repo with a single package, it will fail because it lacks the dependency closure.

Cut clients over in waves: Pilot group → Wave 2 → Wave 3. Never migrate all at once.

9. The Workflow (Rollback)
A process with stages and a tested rollback beats any tool.

If a patch fails in production:

sudo dnf history info last
sudo dnf history undo last -y

Rule: A failed install records nothing in history. Always check history info before you undo.

10. The Decision Table
Scenario	Verdict	Action
Small shop, few servers, no compliance audits	Replace	Open source tools are enough
Mid-size, compliance reporting needed	Maybe	Test the reports you depend on first
Large, dedicated platform team, vendor support needed	Keep	Support and reporting often matter more than the bill
11. Reference Card
Section	Commands
The tools	Foreman (lifecycle), Katello (content), Uyuni (Spacewalk-lineage), Satellite (commercial)
Content sync	dnf install -y createrepo_c · dnf download --resolve --destdir DIR PACKAGE · createrepo_c DIR · cp -al dev stage
Patch audit	dnf updateinfo summary · dnf updateinfo list --security --available · dnf history list · dnf history info last
Migration order	Stand up server → Sync whole repos → Cut over pilot → Waves
Caveats	Compare your own quote · Sync whole repos, not single packages · Do not assume report parity · Check history info before undo
Disclaimer
The terminal output in this guide was verified on RHEL 10.2. Satellite pricing is not public; compare your own quote against what you actually use. Always check the support matrix and reporting capabilities of the replacement tool before you cut over.


