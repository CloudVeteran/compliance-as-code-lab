# Compliance as Code Lab

Mini ATO-style package for a small home lab system. Focus: NIST SP 800-53 families AC, IA, AU, and CM (AC, IA, and CM are mapped so far, and AU is next). Controls are configured on the lab hosts, then written up from the scan results and screenshots. This repository is a working lab package, not a production system.

Status as of 8 December 2026.

Built and documented by Marlon Garcia.

## Summary

| | |
|---|---|
| **What it is** | Mini ATO-style lab package for a small home lab system: STIG assessment evidence, a POA&M draft, and a NIST SP 800-53 Rev 5 control map. Working lab package, not a production system. |
| **Skills shown** | STIG assessment, hardening through Group Policy, evidence collection, POA&M and risk acceptance, control mapping to NIST SP 800-53 Rev 5. |
| **Tools** | STIG Viewer 3.8.1, Windows Server 2025 STIG V1R4, OpenSCAP with the DISA STIG profile, Group Policy, Wazuh all-in-one, VMware Workstation Pro. |
| **Key results** | Domain controller CAT I (31 rules): Open fell from 12 to 3, Not a Finding rose from 17 to 26, score 89% after hardening. Ubuntu member server: OpenSCAP baseline 63 pass, 72 fail (50.85%); hardening in progress. |
| **Evidence** | [Control map](docs/control-map.md) · [POA&M draft](docs/poam-draft.md) · [Build plan](docs/build-plan.md) · [Domain controller evidence](evidence/windows/dc01/) |

## How this maps to GRC work

- **STIG assessment:** Domain controller CAT I findings reviewed in STIG Viewer 3.8.1. Ubuntu member server scanned with OpenSCAP using the DISA STIG profile.
- **Evidence collection:** Dated scan checklists and screenshots of each change, so each result can be traced back to its evidence.
- **POA&M and risk acceptance:** POA&M draft records the open CAT I items risk accepted for this non-production lab. The draft is kept unchanged as a dated record, and this README shows the current status.
- **Control mapping:** [docs/control-map.md](docs/control-map.md) maps the domain controller CAT I rules to NIST SP 800-53 Revision 5 using the official DISA CCI list. AC, IA, and CM are mapped, and AU is next.

## Lab inventory

| System | Platform | Notes |
|---|---|---|
| Domain controller | Windows Server 2025 | AD DS, DNS, and Group Policy configured. |
| Ubuntu member server | Ubuntu 24.04 | Member server. Joined to the domain. |
| SIEM server | Wazuh all-in-one | Collecting logs from the domain controller and the Ubuntu member server. |
| Kali | Control testing only | Not started. Kali is a test tool used only to test the lab's own controls. |

Hypervisor: VMware Workstation Pro. The lab network is host-only.

## Current status

Weeks 1 through 3:

- Domain controller (Windows Server 2025) configured with AD DS, DNS, and Group Policy.
- Ubuntu member server (Ubuntu 24.04) joined to the domain.
- SIEM server configured to collect logs from both hosts.

OpenSCAP STIG baseline on the Ubuntu member server: 63 pass and 72 fail. Ubuntu member server hardening started on 4 December 2026 and is in progress. The Ubuntu member server screenshots from the 4 December 2026 password batch and the 8 December 2026 lockout batch are included in [evidence/linux/ubuntu-member-server/](evidence/linux/ubuntu-member-server/).

Domain controller CAT I findings reviewed in STIG Viewer 3.8.1 against the Windows Server 2025 STIG V1R4. Results are in the table below.

## Domain controller CAT I results

Windows Server 2025 STIG V1R4, 31 CAT I rules, reviewed in STIG Viewer 3.8.1.

| Scan | Date | Not a Finding | Open | Not applicable | Score |
|---|---|---|---|---|---|
| Baseline | 14 November 2026 | 17 | 12 | 2 | |
| After hardening | 15 November 2026 | 26 | 3 | 2 | 89% |

## Remediation

New GPO named Lab-DC-STIG, written and linked to the Domain Controllers OU. It sets seven registry values:

- LmCompatibilityLevel = 5
- RestrictAnonymous = 1
- WinRM Basic authentication off for the client
- WinRM Basic authentication off for the service
- AutoRun / AutoPlay (three settings)

The leftover admin account was removed from Administrators and disabled; OpenSSH Server was also removed.

## Open items and risk acceptance

Three CAT I items remain Open and are risk accepted for this non-production lab:

| STIG ID | Weakness | Notes |
|---|---|---|
| V-278009 | BitLocker not installed on the domain controller | Risk accepted for this lab. See POAM-001 in the draft. The draft still has an unfilled placeholder on host encryption. |
| V-278160 | No DoD PKI root or intermediate certificates | The lab has no DoD PKI or CAC use. |
| V-278161 | No DoD PKI cross-certificates | Same as V-278160. |

## POA&M status

[docs/poam-draft.md](docs/poam-draft.md) is a working draft, kept unchanged in this repository. Its bracketed placeholders are not filled in yet.

The draft still lists POAM-006, POAM-007, and POAM-008 as Open. Those items have since been fixed:

- POAM-006: leftover admin account in Administrators (V-278132)
- POAM-007: OpenSSH Server installed with sshd_config missing (V-285316)
- POAM-008: LmCompatibilityLevel, RestrictAnonymous, WinRM Basic (client and service), and AutoPlay / AutoRun (three settings) were not configured

This README shows the current status, not the draft table.

## Ubuntu member server hardening (in progress)

The Ubuntu 24.04 member server is scanned with OpenSCAP using the DISA STIG profile, and rules are configured in small batches with OpenSCAP remediation. After each change, a login test on a second console confirms login still works.

**Baseline:** OpenSCAP DISA STIG profile scan, 14 November 2026: 63 pass, 72 fail, score 50.85%.

**Account and password batch (4 December 2026):** 13 rules configured with OpenSCAP remediation. Screenshots: [evidence/linux/ubuntu-member-server/](evidence/linux/ubuntu-member-server/).

- Password quality, 8 rules: minlen 15, difok 8, credits -1, with dictcheck and enforcing on.
- login.defs, 3 rules: PASS_MAX_DAYS 60, PASS_MIN_DAYS 1, UMASK 077.
- Empty passwords, 2 rules: nullok removed from the common-* PAM files, and PermitEmptyPasswords no.

Note on the nullok screenshot: the search still finds one nullok entry in /etc/pam.d/sssd-shadowutils. That file is outside the common-* PAM files covered by this batch.

**Account lockout batch (8 December 2026):** 7 faillock rules configured. Screenshots: [evidence/linux/ubuntu-member-server/](evidence/linux/ubuntu-member-server/).

- pam_faillock enabled in common-auth and common-account.
- deny 3: the account locks after 3 failed attempts.
- fail_interval 900: failures are counted over 15 minutes.
- unlock_time 0: a locked account stays locked until an admin unlocks it.
- root_unlock_time 0.
- silent.
- audit.

**Lockout test:** Lockout tested on a throwaway local test user, not on an existing lab account. The test user was locked after 3 failed attempts, and faillock recorded the failures. After an admin reset, the login worked again. The test user was then deleted.

**Control mapping:** [docs/control-map.md](docs/control-map.md) covers the domain controller only, so the Ubuntu member server is not in it yet. The lockout work is a planned AC-7 row, and the password rules are a planned IA-5 row. These will be added when the control map is extended.

**Rescan:** The Ubuntu member server has not been rescanned yet, so there is no after score yet.

**Still in progress:**

- fail delay
- hashing algorithm
- session timeout
- concurrent session limit
- then the audit and logging batch, and a rescan

**Planned POA&M items:** Smartcard login and GRUB bootloader passwords are planned POA&M items. The lab has no PKI for smartcard login, and the bootloader password needs a decision on who holds it.

## Not started yet

- Kali tests of the lab's own controls (Kali is a test tool only)
- Trivy
- AWS, after the January write-up, starting with a billing alarm, then IAM, AWS Config, Security Hub, an IAM evidence script, and Prowler
- trestle / OSCAL packaging

## Where this is going

This lab is being written up as a self-directed RMF home-lab project, targeted for early January 2027. The package will include a system description and boundary, FIPS 199 categorization, a tailored 800-53 control set and control map, an SSP, an assessment plan, a SAR, a POA&M, and a ConMon plan.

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
    linux/
      ubuntu-member-server/
        2026-12-04-ubuntu-login-test.png
        2026-12-04-ubuntu-logindefs.png
        2026-12-04-ubuntu-nullok.png
        2026-12-04-ubuntu-pwquality.png
        2026-12-04-ubuntu-sshd-emptypw.png
        2026-12-08-ubuntu-faillock-enabled.png
        2026-12-08-ubuntu-faillock-conf.png
        2026-12-08-ubuntu-faillock-lockout-test.png
```
