# Compliance as Code Lab

This is my mini ATO-style package for a small home lab system. I focus on NIST SP 800-53 families AC, IA, AU, and CM (AC, IA, and CM are mapped so far, and AU is next). I configure controls on the lab hosts, then I write them up from my scan results and screenshots. This repository is my working lab package, not a production system.

The status below reflects my progress as of 8 December 2026.

## How this maps to GRC work

- **STIG assessment:** I reviewed the domain controller CAT I findings in STIG Viewer 3.8.1, and I scan the Ubuntu member server with OpenSCAP using the DISA STIG profile.
- **Evidence collection:** I keep dated scan checklists and screenshots of each change, so each result can be traced back to its evidence.
- **POA&M and risk acceptance:** I keep a POA&M draft and record the open CAT I items I risk accepted for this non-production lab. I keep the draft unchanged as a dated record, and this README shows the current status.
- **Control mapping:** In `docs/control-map.md`, I mapped the domain controller CAT I rules to NIST SP 800-53 Revision 5 using the official DISA CCI list. AC, IA, and CM are mapped, and AU is next.

## Lab inventory

| System | Platform | Notes |
|---|---|---|
| Domain controller | Windows Server 2025 | I configured AD DS, DNS, and Group Policy. |
| Ubuntu member server | Ubuntu 24.04 | Member server. I joined it to the domain. |
| SIEM server | Wazuh all-in-one | Collecting logs from the domain controller and the Ubuntu member server. |
| Kali | Control testing only | Not started. Kali is a test tool I use only to test my own lab controls. |

I use VMware Workstation Pro as the hypervisor. The lab network is host-only.

## Current status

I have configured Weeks 1 through 3:

- configured the domain controller (Windows Server 2025), with AD DS, DNS, and Group Policy.
- joined the Ubuntu member server (Ubuntu 24.04) to the domain.
- configured the SIEM server to collect logs from both hosts.

My OpenSCAP STIG baseline on the Ubuntu member server shows 63 pass and 72 fail. I started Ubuntu member server hardening on 4 December 2026, and it is in progress. I have not added Ubuntu member server evidence to this repository yet.

I reviewed the domain controller CAT I findings in STIG Viewer 3.8.1 against the Windows Server 2025 STIG V1R4. My results are in the table below.

## Domain controller CAT I results

Windows Server 2025 STIG V1R4, 31 CAT I rules, reviewed in STIG Viewer 3.8.1.

| Scan | Date | Not a Finding | Open | Not applicable | Score |
|---|---|---|---|---|---|
| Baseline | 14 November 2026 | 17 | 12 | 2 | |
| After hardening | 15 November 2026 | 26 | 3 | 2 | 89% |

## Fixes made

I wrote a new GPO named Lab-DC-STIG and linked it to the Domain Controllers OU. It sets seven registry values:

- LmCompatibilityLevel = 5
- RestrictAnonymous = 1
- WinRM Basic authentication off for the client
- WinRM Basic authentication off for the service
- AutoRun / AutoPlay (three settings)

I removed the leftover admin account from Administrators and disabled it; also removed OpenSSH Server.

## Open items and risk acceptance

Three CAT I items remain Open, and I risk accepted them for this non-production lab:

| STIG ID | Weakness | Notes |
|---|---|---|
| V-278009 | BitLocker not installed on the domain controller | I risk accepted this for my lab. See POAM-001 in the draft. The draft still has an unfilled placeholder on host encryption. |
| V-278160 | No DoD PKI root or intermediate certificates | My lab has no DoD PKI or CAC use. |
| V-278161 | No DoD PKI cross-certificates | Same as V-278160. |

## POA&M status

`docs/poam-draft.md` is my working draft, and I keep it unchanged in this repository. I have not filled in its bracketed placeholders yet.

The draft still lists POAM-006, POAM-007, and POAM-008 as Open. I have since fixed those items:

- POAM-006: leftover admin account in Administrators (V-278132)
- POAM-007: OpenSSH Server installed with sshd_config missing (V-285316)
- POAM-008: LmCompatibilityLevel, RestrictAnonymous, WinRM Basic (client and service), and AutoPlay / AutoRun (three settings) were not configured

This README shows my current status, not the draft table.

## Ubuntu member server hardening (in progress)

I scan this Ubuntu 24.04 member server with OpenSCAP using the DISA STIG profile, and I configure rules in small batches with OpenSCAP remediation. After each change, I run a login test on a second console to confirm I can still log in.

**Baseline:** OpenSCAP DISA STIG profile scan, 14 November 2026: 63 pass, 72 fail, score 50.85%.

**Account and password batch (4 December 2026):** I configured 13 rules with OpenSCAP remediation.

- Password quality, 8 rules: minlen 15, difok 8, credits -1, with dictcheck and enforcing on.
- login.defs, 3 rules: PASS_MAX_DAYS 60, PASS_MIN_DAYS 1, UMASK 077.
- Empty passwords, 2 rules: nullok removed from the common-* PAM files, and PermitEmptyPasswords no.

**Account lockout batch (8 December 2026):** I configured 7 faillock rules.

- pam_faillock enabled in common-auth and common-account.
- deny 3: the account locks after 3 failed attempts.
- fail_interval 900: failures are counted over 15 minutes.
- unlock_time 0: a locked account stays locked until an admin unlocks it.
- root_unlock_time 0.
- silent.
- audit.

**Lockout test:** I tested the lockout on a throwaway local test user, not on my own account. The test user was locked after 3 failed attempts, and faillock recorded the failures. After an admin reset, the login worked again. I then deleted the test user.

**Control mapping:** `docs/control-map.md` covers the domain controller only, so the Ubuntu member server is not in it yet. The lockout work is a planned AC-7 row, and the password rules are a planned IA-5 row. I will add them when I extend the control map.

**Rescan:** I have not rescanned the Ubuntu member server yet, so there is no after score yet.

**Still in progress:**

- fail delay
- hashing algorithm
- session timeout
- concurrent session limit
- then the audit and logging batch, and a rescan

**Planned POA&M items:** Smartcard login and GRUB bootloader passwords are planned POA&M items. My lab has no PKI for smartcard login, and the bootloader password needs a decision on who holds it.

## What I have not started yet

- Kali tests of my own lab controls (Kali is a test tool only)
- Trivy
- AWS, after the January write-up, starting with a billing alarm, then IAM, AWS Config, Security Hub, an IAM evidence script, and Prowler
- trestle / OSCAL packaging

## Where this is going

I am writing up this lab as a self-directed RMF home-lab project, targeted for early January 2027. The package will include a system description and boundary, FIPS 199 categorization, a tailored 800-53 control set and control map, an SSP, an assessment plan, a SAR, a POA&M, and a ConMon plan.

## Repository layout

```
compliance-as-code-lab/
  README.md
  .gitignore
  docs/
    build-plan.md
    poam-draft.md
    control-map.md
  evidence/
    windows/
      dc01/
        2026-11-14-dc01-admin-groups.png
        2026-11-14-dc01-cat1-registry.png
        2026-11-14-dc01-cat1-secpol.png
        2026-11-14-dc01-ntds-acl.png
        2026-11-14-dc01-ws2025-stig.cklb
        2026-11-15-dc01-admin-cleanup.png
        2026-11-15-dc01-cat1-after.cklb
        2026-11-15-dc01-cat1-totals.png
        2026-11-15-dc01-gpo-link.png
        2026-11-15-dc01-gpo-verify.png
        2026-11-15-dc01-openssh-removed.png
```
