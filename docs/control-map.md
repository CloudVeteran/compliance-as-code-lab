# DC01 CAT I control map (NIST SP 800-53 Rev 5 AC, IA, AU, and CM)

This map covers DC01 only. I assessed the Windows Server 2025 STIG V1R4 CAT I rules in STIG Viewer 3.8.1 on 14 November 2026 (baseline) and 15 November 2026 (after). I did not assess CAT II or CAT III rules.

UBU01, Wazuh, and AWS evidence are not in this repository yet.

The checklists do not include a filled 800-53 control field (`ia_controls` is empty on these rules). I mapped each CAT I rule's CCI list to NIST SP 800-53 Revision 5 using the official DISA CCI list, `U_CCI_List.xml`, version 2025-01-23, published 23 January 2025, from https://dl.dod.cyber.mil/wp-content/uploads/stigs/zip/U_CCI_List.zip. I include a rule in the tables below only when at least one of its Revision 5 mappings is in the AC, IA, AU, or CM families. No CAT I rule in this assessment maps to AU. Rules that map only to other families, and extra mappings outside AC, IA, AU, and CM, are in [Outside this map](#outside-this-map).

Checklist status values are written here as Not a Finding, Open, or N/A. The CAT I totals below are from the two checklists (31 CAT I rules) and match the README:

| Scan | Date | Not a Finding | Open | N/A |
|---|---|---|---|---|
| Baseline | 14 November 2026 | 17 | 12 | 2 |
| After hardening | 15 November 2026 | 26 | 3 | 2 |

Evidence files:

- Baseline checklist: [evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb)
- After checklist: [evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb)
- After totals in STIG Viewer: [evidence/windows/dc01/2026-11-15-dc01-cat1-totals.png](../evidence/windows/dc01/2026-11-15-dc01-cat1-totals.png)

I link a screenshot on a row only when it clearly shows that setting. The after checklist status is the source of truth for the After column. Some after checklist `finding_details` fields still hold the baseline text; I do not treat those stale details as the current result.

The POA&M draft in [docs/poam-draft.md](poam-draft.md) still lists POAM-006, POAM-007, and POAM-008 as Open. I have since fixed those items, as the after checklist and README show. I keep the draft unchanged in this repository.

## AC family

### AC-3 Access Enforcement

| STIG ID | Title | Baseline | After | Evidence | Status note |
|---|---|---|---|---|---|
| V-277997 | Local volumes must use NTFS | Not a Finding | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Not a Finding |

CCI: CCI-000213.

### AC-6 (10) Prohibit Non-Privileged Users from Executing Privileged Functions

| STIG ID | Title | Baseline | After | Evidence | Status note |
|---|---|---|---|---|---|
| V-278132 | Only administrators responsible for the domain controller may have Administrator rights | Open | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb), [baseline Administrators membership](../evidence/windows/dc01/2026-11-14-dc01-admin-groups.png), [after cleanup](../evidence/windows/dc01/2026-11-15-dc01-admin-cleanup.png) | Not a Finding. I removed the leftover admin account from Administrators and disabled it. The draft still lists this as POAM-006. |
| V-278138 | Permissions on Active Directory data files | Not a Finding | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb), [NTDS ACL](../evidence/windows/dc01/2026-11-14-dc01-ntds-acl.png) | Not a Finding. This rule also maps to SI-11; see Outside this map. |
| V-278139 | Active Directory SYSVOL access permissions | Not a Finding | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Not a Finding |
| V-278140 | Active Directory GPO access permissions | Not a Finding | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Not a Finding |
| V-278141 | Domain Controllers OU access permissions | Not a Finding | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Not a Finding |
| V-278142 | Organization-created OU access permissions | Not a Finding | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Not a Finding |
| V-278177 | Administrator rights on a member server or stand-alone system | N/A | N/A | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | N/A. DC01 is a domain controller; this rule applies to member servers only. |
| V-278242 | "Act as part of the operating system" user right must not be assigned | Not a Finding | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Not a Finding |
| V-278246 | "Create a token object" user right must not be assigned | Not a Finding | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Not a Finding |
| V-278250 | "Debug programs" user right must be assigned only to Administrators | Not a Finding | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Not a Finding |

CCI: CCI-002235. V-278138 also lists CCI-001314.

## IA family

### IA-5 (1) Password-Based Authentication

| STIG ID | Title | Baseline | After | Evidence | Status note |
|---|---|---|---|---|---|
| V-278040 | Reversible password encryption must be disabled | Not a Finding | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Not a Finding |

CCI: CCI-004062, mapped to IA-5 (1) (d).

### IA-5 (2) Public Key-Based Authentication

| STIG ID | Title | Baseline | After | Evidence | Status note |
|---|---|---|---|---|---|
| V-278160 | Domain controller PKI certificates must be issued by the DoW PKI or an approved ECA | Open | Open | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Open (risk accepted, POAM-002). The lab has no DoD PKI or CAC use. The draft also lists SC-17; that control is not in the CCI mapping for this rule. |
| V-278161 | PKI certificates associated with user accounts must be issued by a DoW PKI or an approved ECA | Open | Open | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Open (risk accepted, POAM-003). Same basis as V-278160. |

CCI: CCI-000185, mapped to IA-5 (2) (b) (1).

### IA-2 (2) Multifactor Authentication to Non-Privileged Accounts

| STIG ID | Title | Baseline | After | Evidence | Status note |
|---|---|---|---|---|---|
| V-285316 | OpenSSH must not allow blank passwords | Open | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb), [baseline STIG Viewer view](../evidence/windows/dc01/2026-11-14-dc01-cat1-secpol.png), [OpenSSH Server removed](../evidence/windows/dc01/2026-11-15-dc01-openssh-removed.png) | Not a Finding. I removed the OpenSSH Server capability. The draft still lists this as POAM-007 (the draft maps it to CM-7; the CCI maps to IA-2 (2)). |

CCI: CCI-000766.

## AU family

No CAT I rule in this assessment maps to an AU family control.

## CM family

### CM-6 Configuration Settings

| STIG ID | Title | Baseline | After | Evidence | Status note |
|---|---|---|---|---|---|
| V-277987 | Administrative accounts must not be used with internet applications | Not a Finding | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Not a Finding. This rule also maps to SI-11; see Outside this map. |
| V-278146 | Prevent anonymous access to nonpublic directory data | Not a Finding | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Not a Finding |
| V-278190 | Credential Guard on domain-joined member servers | N/A | N/A | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | N/A. DC01 is a domain controller; this rule applies to member servers only. |
| V-278196 | Prevent network use of local accounts with blank passwords | Not a Finding | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Not a Finding |
| V-278215 | Disallow anonymous SID/Name translation | Not a Finding | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Not a Finding |
| V-278216 | Disallow anonymous SAM account enumeration | Not a Finding | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Not a Finding |
| V-278225 | LAN Manager authentication level must send NTLMv2 only and refuse LM and NTLM | Open | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb), [GPO link](../evidence/windows/dc01/2026-11-15-dc01-gpo-link.png), [registry verify](../evidence/windows/dc01/2026-11-15-dc01-gpo-verify.png) | Not a Finding. I configured `LmCompatibilityLevel = 5` in the Lab-DC-STIG GPO and linked that GPO to the Domain Controllers OU. The draft still lists this under POAM-008. |

CCI: CCI-000366, except V-277987 also lists CCI-001312.

### CM-7 (2) Prevent Program Execution

| STIG ID | Title | Baseline | After | Evidence | Status note |
|---|---|---|---|---|---|
| V-278099 | AutoPlay must be turned off for nonvolume devices | Open | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb), [GPO link](../evidence/windows/dc01/2026-11-15-dc01-gpo-link.png), [registry verify](../evidence/windows/dc01/2026-11-15-dc01-gpo-verify.png) | Not a Finding. I configured `NoAutoplayfornonVolume = 1` in Lab-DC-STIG. The draft still lists this under POAM-008. |
| V-278100 | Default AutoRun behavior must prevent AutoRun commands | Open | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb), [GPO link](../evidence/windows/dc01/2026-11-15-dc01-gpo-link.png), [registry verify](../evidence/windows/dc01/2026-11-15-dc01-gpo-verify.png) | Not a Finding. I configured `NoAutorun = 1` in Lab-DC-STIG. The draft still lists this under POAM-008. |
| V-278101 | AutoPlay must be disabled for all drives | Open | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb), [baseline STIG Viewer view](../evidence/windows/dc01/2026-11-14-dc01-cat1-registry.png), [GPO link](../evidence/windows/dc01/2026-11-15-dc01-gpo-link.png), [registry verify](../evidence/windows/dc01/2026-11-15-dc01-gpo-verify.png) | Not a Finding. I configured `NoDriveTypeAutoRun = 255` in Lab-DC-STIG. The draft still lists this under POAM-008. |

CCI: CCI-001764.

### CM-11 (2) Software Installation with Privileged Status

| STIG ID | Title | Baseline | After | Evidence | Status note |
|---|---|---|---|---|---|
| V-278121 | Windows Installer Always install with elevated privileges must be disabled | Not a Finding | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Not a Finding |

CCI: CCI-003980.

## Outside this map

These CAT I rules map only to families other than AC, IA, AU, and CM, so I do not force them into the tables above. After status still comes from the checklists.

| STIG ID | Title | DISA CCI to Rev 5 mapping | Baseline | After | Evidence | Status note |
|---|---|---|---|---|---|---|
| V-278009 | Data-at-rest cryptographic protection (BitLocker) | CCI-001199, CCI-002475, CCI-002476 to SC-28 and SC-28 (1) | Open | Open | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb), [after totals, rule open](../evidence/windows/dc01/2026-11-15-dc01-cat1-totals.png) | Open (risk accepted, POAM-001). BitLocker is not installed on DC01. |
| V-278125 | WinRM client must not use Basic authentication | CCI-000877 to MA-4 c | Open | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb), [GPO link](../evidence/windows/dc01/2026-11-15-dc01-gpo-link.png), [registry verify](../evidence/windows/dc01/2026-11-15-dc01-gpo-verify.png) | Not a Finding. I configured WinRM client Basic authentication off in Lab-DC-STIG. The draft lists this under POAM-008 with IA-2, AC-3, AC-17, and CM-7; the CCI maps to MA-4. |
| V-278128 | WinRM service must not use Basic authentication | CCI-000877 to MA-4 c | Open | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb), [GPO link](../evidence/windows/dc01/2026-11-15-dc01-gpo-link.png), [registry verify](../evidence/windows/dc01/2026-11-15-dc01-gpo-verify.png) | Not a Finding. I configured WinRM service Basic authentication off in Lab-DC-STIG. Same POAM-008 note as V-278125. |
| V-278217 | Must not allow anonymous enumeration of shares | CCI-001090 to SC-4 | Open | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb), [GPO link](../evidence/windows/dc01/2026-11-15-dc01-gpo-link.png), [registry verify](../evidence/windows/dc01/2026-11-15-dc01-gpo-verify.png) | Not a Finding. I configured `RestrictAnonymous = 1` in Lab-DC-STIG. The draft lists this under POAM-008; the CCI maps to SC-4. |
| V-278219 | Restrict anonymous access to Named Pipes and Shares | CCI-001090 to SC-4 | Not a Finding | Not a Finding | [Baseline checklist](../evidence/windows/dc01/2026-11-14-dc01-ws2025-stig.cklb), [after checklist](../evidence/windows/dc01/2026-11-15-dc01-cat1-after.cklb) | Not a Finding |

Two in-map rules also have a second CCI outside AC, IA, AU, and CM:

- V-277987 also lists CCI-001312, which maps to SI-11 a.
- V-278138 also lists CCI-001314, which maps to SI-11 b.
