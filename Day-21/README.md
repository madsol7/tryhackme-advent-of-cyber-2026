# Day 21 – Advent of Cyber 2026

## Challenge overview

**Room:** Top of the Stairs

**Topic:** privilege escalation:

**Difficulty:** easy

**Date completed:** 24 December 2026

## Objectives ##
- What privilege escalation is, and why a low-privilege foothold isn't the same as controlling a machine
- How trusted, privileged Linux components can become the route to root
- How to enumerate a machine to find and confirm a weakness before exploiting it
- How to escalate from an ordinary user to root, verify it, and understand the defense
# Study notes
## Core concept: privilege escalation
A foothold (a working login as a low-privilege user) is not the same as ownership (the ability to read, change, or destroy anything on a system).
Privilege escalation is the bridge between the two: moving from a lower-permission account to a higher-permission one by abusing a flaw or misconfiguration.
Two directions:
Vertical — ordinary user → admin/root on the same machine.
Horizontal — one ordinary user → a different ordinary account at the same permission level.
Root is the all-powerful Linux account, UID 0, able to read/write/run anything with no restriction.

## The SUID mechanism
Normally a program runs with the privileges of whoever launched it.
The SUID (set user ID) bit makes a program run with the privileges of the file's owner instead.
Visible in ls -l as an s in place of the owner's execute bit:
-rwsr-xr-x 1 root root 68208 Mar 23 2024 /usr/bin/passwd
Safe when intended (e.g. passwd briefly needing root to update the password file). Dangerous when an SUID program can be tricked into running arbitrary commands — then anyone who runs it becomes root.
A capital S in that position (instead of lowercase s) means SUID is set but the execute bit itself is missing — the program can't actually be run that way.
Historical examples of the pattern
PwnKit (CVE-2021-4034) — flaw in pkexec/polkit, shipped by default on major distros, hidden since 2009, disclosed 2022. Any local user could gain full root.
Baron Samedit (CVE-2021-3156) — flaw in sudo itself, disclosed 2021. Let almost any local user become root without a password, via an argument-parsing bug.
Pattern: the route to root is rarely exotic — it's a trusted, everyday, SUID-root tool with a hidden logic flaw.

## This room's target: CVE-2025-32463 (sudo)
Affects sudo releases 1.9.14 through 1.9.17.
Fixed in 1.9.17p1.
CVSS: 9.3 (Critical) per the CVE assigner; 7.8 (High) per NVD, since NVD assumes an attacker needs local account access first — which an attacker in this scenario already has.
sudo is itself an SUID-root binary, which is exactly why a logic flaw inside it can hand out root.
The bug
Abused option: --chroot / -R.
Normally --chroot tells sudo to treat a user-named directory as a fake filesystem root.
The flaw: sudo resolves paths inside that fake root before it checks the sudoers policy that should authorize the request — an ordering/logic mistake (check happens too late).
No sudoers entry is required to exploit it — sudo -l showing "not allowed" is irrelevant to this attack.
Exploit mechanics (conceptual)
Build a scratch directory to act as a fake root; copy /etc/group into it so group lookups still resolve normally.
Plant a malicious nsswitch.conf in the fake root, pointing user lookups at an attacker-controlled location.
Compile a small shared library whose constructor function (runs automatically on load, before anything else) calls setreuid(0,0) / setregid(0,0) and spawns a shell.
Trigger sudo's chroot path resolution against the fake root so it loads that rogue library as root before any policy check occurs.
Result: shell prompt changes from $ to #, with the username now root.

## Verifying root
Always confirm a changed prompt rather than trusting it — re-run id.
Before: uid=1001(bandit-hunter) gid=1001(bandit-hunter) groups=1001(bandit-hunter)
After: uid=0(root) gid=0(root) groups=0(root),1001(bandit-hunter) (original user trails as a supplementary group).

## Enumeration-first methodology

The transferable pattern, independent of the specific CVE:
Who am I? → id
What's installed / what version? → e.g. sudo --version
What am I allowed to do? → e.g. sudo -l
Only then: understand why a flaw grants access, and finally exploit + verify.
Enumerate → Understand → Exploit → Verify.

## Defense takeaways
Patch: upgrading past the vulnerable range closes the flaw outright (sudo ≥ 1.9.17p1 for CVE-2025-32463).
Least privilege: keep accounts and sudoers options trimmed to only what's genuinely needed, so a single logic bug has less to grab onto.
A patched, hardened box stops the attack at the foothold stage, it never reaches root.
Patch: upgrading past the vulnerable range closes the flaw outright (sudo ≥ 1.9.17p1 for CVE-2025-32463).
Least privilege: keep accounts and sudoers options trimmed to only what's genuinely needed, so a single logic bug has less to grab onto.
A patched, hardened box stops the attack at the foothold stage — it never reaches root.
