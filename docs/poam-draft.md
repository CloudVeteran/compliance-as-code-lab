# POA&M (draft, Week 3), Mini ATO Lab

| ID | Weakness | Source / Rule | Control | Risk | Planned action | Milestone | Status |
|---|---|---|---|---|---|---|---|
| POAM-001 | BitLocker not installed on DC01 | WS2025 STIG V-278009 (CAT I) | SC-28 | [Low/Mod] | Risk accepted: lab VM on an encrypted host [confirm host encryption], no sensitive data | Revisit at Week 6 | Open, risk accepted |
| POAM-002 | No DoD PKI root/intermediate certs | V-278160 (CAT I) | IA-5(2), SC-17 | Low | Risk accepted: lab has no DoD PKI or CAC use | N/A for lab | Open, risk accepted |
| POAM-003 | No DoD PKI cross-certs | V-278161 (CAT I) | IA-5(2), SC-17 | Low | Risk accepted, same as POAM-002 | N/A for lab | Open, risk accepted |
| POAM-004 | FIPS mode not enabled on UBU01 | OpenSCAP STIG [rule id from report] | SC-13 | [Low/Mod] | Risk accepted: FIPS needs Ubuntu Pro; lab only | Revisit at Week 6 | Open, risk accepted |
| POAM-005 | Linux GPO logon rights logged, not enforced | sssd ad_gpo_access_control = permissive | AC-3, CM-6 | [Low/Mod] | Test enforcing mode with a snapshot; else keep as deviation | Week 4 | Open |
| POAM-006 | Leftover local admin account in Administrators | V-278132 (CAT I) | AC-2, AC-6 | Mod | Remove or disable the account | Week 4 | Open |
| POAM-007 | OpenSSH installed, sshd_config missing | V-285316 (CAT I) | CM-7 | Mod | Remove OpenSSH Server (not needed) | Week 4 | Open |
| POAM-008 | LmCompat, RestrictAnonymous, WinRM Basic x2, AutoPlay x3 not set | V-278225, -217, -128, -125, -101, -100, -099 | IA-2, AC-3, AC-17, CM-7 | Mod | Set via a new GPO linked to the Domain Controllers OU (Lab-Servers-STIG only covers Servers), gpupdate, re-verify | Week 4 | Open |
