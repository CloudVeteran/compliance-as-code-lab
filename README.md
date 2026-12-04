# Compliance as Code Lab

This is my mini ATO-style package for a small home lab system. I focus on NIST SP 800-53 families AC, IA, AU, and CM. I configure controls on the lab hosts, then I write them up from my scan results and screenshots. This repository is my working lab package, not a production system.

The status below reflects my progress as of 16 November 2026.

## Lab inventory

| Host | Role | Notes |
|---|---|---|
| DC01 | Windows Server 2025 | Domain controller for `lab.internal`. I configured AD DS, DNS, and Group Policy. |
| UBU01 | Ubuntu 24.04 | Member server. I joined it to the domain. |
| WAZUH01 | Wazuh all-in-one | Collecting logs from DC01 and UBU01. |
| KALI01 | Control testing only | Not started. Kali is a test tool I use only to test my own lab controls. |

I use VMware Workstation Pro as the hypervisor. The lab network is host-only.

## Current status

I have configured Weeks 1 through 3:

- configured DC01 as a Windows Server 2025 domain controller for `lab.internal`, with AD DS, DNS, and Group Policy.
- joined UBU01 (Ubuntu 24.04) to the domain.
- configured WAZUH01 to collect logs from both hosts.

My OpenSCAP STIG baseline on UBU01 shows 63 pass and 72 fail. I have not remediated it yet, and have not added UBU01 evidence to this repository yet.

I reviewed the DC01 CAT I findings in STIG Viewer 3.8.1 against the Windows Server 2025 STIG V1R4. My results are in the table below.

## DC01 CAT I results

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
| V-278009 | BitLocker not installed on DC01 | I risk accepted this for my lab. See POAM-001 in the draft. The draft still has an unfilled placeholder on host encryption. |
| V-278160 | No DoD PKI root or intermediate certificates | My lab has no DoD PKI or CAC use. |
| V-278161 | No DoD PKI cross-certificates | Same as V-278160. |

## POA&M status

`docs/poam-draft.md` is my working draft, and I keep it unchanged in this repository. I have not filled in its bracketed placeholders yet.

The draft still lists POAM-006, POAM-007, and POAM-008 as Open. I have since fixed those items:

- POAM-006: leftover admin account in Administrators (V-278132)
- POAM-007: OpenSSH Server installed with sshd_config missing (V-285316)
- POAM-008: LmCompatibilityLevel, RestrictAnonymous, WinRM Basic (client and service), and AutoPlay / AutoRun (three settings) were not configured

This README shows my current status, not the draft table.

## What I have not started yet

- UBU01 hardening and rescan
- Kali tests of my own lab controls (Kali is a test tool only)
- Trivy
- AWS, starting with a billing alarm, then IAM, AWS Config, Security Hub, an IAM evidence script, and Prowler
- trestle / OSCAL packaging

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
