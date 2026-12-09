> Original 6-week build plan, kept as a planning record. Current status is in the [README](../README.md). Some files named in this plan are coaching material and are not in this repository.

# Mini ATO Home Lab: 6-Week Build Plan

Owner: Marlon Garcia
Start: week of Mon Nov 2, 2026 (after Security+)
Pace: evenings, about 8 to 10 hours per week
Role of this plan: coaching only. You build, configure, scan, and write everything yourself.

## What you are building

A small "system" you can write an ATO-style package for:

- **Hypervisor:** VMware Workstation Pro (free for personal and commercial use, no key; Player is discontinued). See 02-hardware-sizing.md.
- **DC01:** Windows Server (2025 or 2022 evaluation) running AD DS, DNS, Group Policy.
- **UBU01:** Ubuntu Server 24.04 LTS member server joined to the domain.
- **WAZUH01:** Ubuntu Server 24.04 running the Wazuh all-in-one stack (server, indexer, dashboard), with agents on DC01 and UBU01.
- **KALI01:** used only to test your own controls (lockout, SSH settings, logging). Small role.
- **Scanning:** SCC (SCAP Compliance Checker) for Windows, OpenSCAP with ComplianceAsCode / SCAP Security Guide content for Ubuntu, results reviewed as checklists in STIG Viewer.
- **AWS (free tier, one region):** IAM, AWS Config (a few resource types), Security Hub (trial window only), and a Python boto3 script that writes IAM settings to JSON evidence.
- **Package:** SSP excerpt, POA&M, control map for NIST SP 800-53 AC, IA, AU, CM using your own scan output as evidence.
- **Publish:** GitHub repo with READMEs and screenshots.

## Ground rules for the whole build

1. Snapshot every VM before any hardening step. Name snapshots by date and step.
2. Save raw evidence the moment you produce it (scan results, CKL/CKLB files, screenshots, command output) into the `evidence/` folder with the date in the file name.
3. Keep a running `notes/build-log.md`: date, what you did, what broke, how you fixed it. This feeds 04-story-bank.md.
4. Never commit secrets, passwords, AWS keys, or Wazuh install files (`wazuh-install-files.tar` holds passwords). Add them to `.gitignore` on day one.
5. Lab network is host-only or NAT. Kali only ever points at your own lab VMs.

## Network sketch (suggested)

| Host | Role | IP (example, VMnet host-only or custom NAT) |
|---|---|---|
| DC01 | AD DS, DNS | 10.10.10.10 |
| UBU01 | Domain member | 10.10.10.20 |
| WAZUH01 | Wazuh all-in-one | 10.10.10.30 |
| KALI01 | Control testing | 10.10.10.50 |

Domain name example: `lab.internal` (any non-public name is fine; `.local` can conflict with mDNS on some Linux setups, so `lab.internal` style names also work).

---

## Week 1 (Nov 2 to Nov 8): Host ready, domain controller up

**Milestone:** A working Active Directory domain with DNS and a baseline Group Policy structure.

Tasks:
- Run the host checks in 02-hardware-sizing.md (virtualization enabled, RAM, free disk).
- Install VMware Workstation Pro from the Broadcom Support Portal (free Basic account).
- Create the lab virtual network (host-only or custom NAT) and write down the subnet.
- Download the Windows Server evaluation ISO. Activate it online within the first 10 days or it shuts down. Note the 180-day evaluation clock in your build log.
- Install DC01 (Desktop Experience), static IP, rename, install AD DS, promote to a new forest, confirm DNS.
- Create an OU structure (for example `Lab/Servers`, `Lab/Users`, `Lab/Admins`, `Lab/ServiceAccounts`), a separate admin account for yourself, and two test users.
- Create one empty GPO linked to `Lab/Servers` so you have a place for STIG settings later.
- Start the GitHub repo (private for now) with the structure below and `.gitignore`.

Done when:
- [ ] DC01 is activated and the evaluation expiry date is in the build log
- [ ] `Get-ADDomain` and `nslookup` for the domain both return correct results
- [ ] OU structure and test accounts exist; screenshot of ADUC saved to `evidence/`
- [ ] Pre-hardening snapshot of DC01 taken
- [ ] Repo created, `.gitignore` committed, build log started

## Week 2 (Nov 9 to Nov 15): Member server joined, Wazuh collecting

**Milestone:** UBU01 joined to the domain, and Wazuh showing events from both DC01 and UBU01.

Tasks:
- Install UBU01 (Ubuntu Server 24.04), point DNS at DC01, join the domain (realmd + sssd + adcli is the common path). Confirm a domain user can log in.
- Install WAZUH01 (Ubuntu Server 24.04) with the size from 02-hardware-sizing.md. Run the official installation assistant (`wazuh-install.sh -a`). Store the admin password outside the repo.
- After install, disable the Wazuh package repo as the Wazuh quickstart recommends, so an update does not break the stack mid-project.
- Install the Wazuh agent on DC01 and UBU01; confirm both show Active in the dashboard.
- On DC01, confirm Windows Security log events (logons, account changes) reach Wazuh. On UBU01, confirm auth and sudo events arrive.
- Snapshot all three VMs.

Done when:
- [ ] `realm list` on UBU01 shows the domain; a domain account can SSH in
- [ ] Both agents Active in the Wazuh dashboard (screenshot)
- [ ] One Windows logon event and one Linux sudo event found in Wazuh (screenshots)
- [ ] Snapshots taken; build log updated

## Week 3 (Nov 16 to Nov 22): Baseline scans, then harden Windows

**Milestone:** Pre-hardening scan results for both servers saved, and DC01 hardened against the Windows Server STIG with a rescan showing the change.

Tasks:
- Download from DoD Cyber Exchange (public.cyber.mil): SCC for Windows, STIG Viewer 3.x, the Windows Server STIG and its SCAP benchmark (match your Server version; the Server STIG covers both member server and domain controller checks), and the DISA GPO package.
- Run SCC on DC01 for a **baseline** scan. Save the HTML report and the checklist output (CKL/CKLB).
- On UBU01, install OpenSCAP and get current ComplianceAsCode content for Ubuntu 24.04 (`ssg-ubuntu2404-ds.xml`; Ubuntu's packaged SSG may not include it). Run a **baseline** scan with the STIG profile and save `results.xml` and `report.html`. Do not remediate Ubuntu yet.
- Import both results into STIG Viewer as checklists. Note the counts of open findings by category (CAT I, II, III) in your build log.
- Harden DC01: import the relevant DISA GPO settings into your Servers / Domain Controllers GPOs, test, then `gpupdate /force`. Record any setting you deliberately skip and why (that becomes a POA&M item or an accepted risk).
- Rescan DC01 with SCC. Compare with the baseline.

Done when:
- [ ] Baseline SCC results for DC01 and baseline OpenSCAP results for UBU01 saved in `evidence/scans/`
- [ ] Both loaded as checklists in STIG Viewer (screenshot)
- [ ] DC01 rescan saved; before and after numbers recorded from your own output
- [ ] Skipped settings listed with a reason in `docs/deviations.md`

## Week 4 (Nov 23 to Nov 29, Thanksgiving week, plan for less time): Harden Ubuntu, test controls

**Milestone:** UBU01 hardened and rescanned, and your controls tested from Kali with the evidence visible in Wazuh.

Tasks:
- Snapshot UBU01. Apply STIG remediation in small batches (OpenSCAP can generate a remediation script or Ansible playbook from the profile; review it before running). Keep SSH and SSSD working after each batch.
- Rescan UBU01 with the same profile and content version. Save results and update the STIG Viewer checklist.
- Bring up KALI01 (small, can be headless). Run only tests against your own controls, for example:
  - repeated failed logins against a test account to confirm lockout (AC-7) and that Wazuh alerts on it (AU-6)
  - SSH config check from the outside (protocol, ciphers, root login disabled) against UBU01
  - an nmap scan of your lab subnet to confirm only expected ports are open (CM-7)
- Capture Wazuh alerts that match each test.
- Optional if time: review Wazuh's own SCA (configuration assessment) results for both agents and note how they compare with your SCAP results.

Done when:
- [ ] UBU01 rescan saved; before and after numbers recorded from your own output
- [ ] At least 3 Kali tests run, each with a matching Wazuh screenshot
- [ ] Kali VM shut down when not testing
- [ ] Build log updated with anything that broke during hardening and how you fixed it

## Week 5 (Nov 30 to Dec 6): AWS guardrail, evidence script

**Milestone:** AWS account guarded against surprise spend, IAM evidence captured by your own script, Config and Security Hub findings captured, then paid features turned off.

Tasks:
- Do 03-aws-cost-guardrail.md steps 1 to 6 **before** enabling Config or Security Hub.
- Set up IAM: password policy, MFA on your admin identity, one test user with no MFA and one older access key (so your script has something to find), least-privilege read-only role or user for the script.
- Write `aws/iam_evidence.py` (boto3) that writes JSON with: account password policy, account summary, per-user MFA status, access key IDs (last 4 characters only), key age in days, last used date, console password presence, and a timestamp and account ID in the header. Use the IAM credential report plus `list_users`, `list_mfa_devices`, `list_access_keys`, `get_access_key_last_used`, `get_account_password_policy`, `get_account_summary`.
- Map each JSON field to a control (for example IA-5(1) password policy, IA-2(1) MFA, AC-2 accounts, IA-5 key age / rotation). Write the mapping in `aws/README.md`.
- Enable AWS Config in one region recording only IAM resource types, add a few managed IAM rules, capture compliance screenshots.
- Enable Security Hub in the same region, one standard only, capture findings for IAM controls, then disable it per the teardown list. Put a calendar reminder for day 20 of the trial.
- Run the teardown list and confirm the bill.

Done when:
- [ ] Zero-spend budget, cost budget, and billing alerts confirmed working (test email received)
- [ ] `iam_evidence.py` runs and produces JSON in `evidence/aws/` with no secrets in it
- [ ] Config rule results and Security Hub findings screenshots saved
- [ ] Config recorder stopped and Security Hub disabled after capture; Billing page screenshot saved
- [ ] Script access key deleted or deactivated

## Week 6 (Dec 7 to Dec 13): Write the package, publish

**Milestone:** SSP excerpt, POA&M, and control map written from your own evidence, and the repo public with READMEs and screenshots.

Tasks:
- **Control map** (`docs/control-map.md`): for each selected control in AC, IA, AU, CM, list the implementation in your lab, the evidence file path, and status (implemented, partially implemented, planned). Suggested starting set: AC-2, AC-3, AC-6, AC-7, AC-17; IA-2, IA-2(1), IA-5, IA-5(1); AU-2, AU-3, AU-6, AU-9, AU-12; CM-2, CM-6, CM-7, CM-8. Only include controls you can point to evidence for.
- **SSP excerpt** (`docs/ssp-excerpt.md`): system name, boundary description and diagram, components, and control implementation statements for about 6 to 10 of the controls above, written in the "The system ..." style.
- **POA&M** (`docs/poam.md` or `.csv`): every open finding you chose not to fix or could not fix, with weakness, source (scan file and rule ID), severity, planned milestone, and status. Use real items from your rescans.
- Review every screenshot and file for secrets, internal IPs you care about, and personal data. Blur where needed.
- Write the top-level README (what it is, diagram, how to reproduce, what you learned) and a README in each folder.
- Make the repo public.

Done when:
- [ ] Every control map row points to a real file in `evidence/`
- [ ] POA&M items trace to specific rule IDs in your scan output
- [ ] Repo public; a friend or mentor can follow the README without asking you questions
- [ ] 04-story-bank.md filled in with your actual results

---

## Suggested GitHub repo structure

```
mini-ato-lab/
  README.md                  # overview, diagram, scope, how to reproduce, lessons learned
  .gitignore                 # secrets, *.tar, *.ova, *.vmdk, credentials, .env
  docs/
    architecture.md          # boundary, network diagram, VM inventory (CM-8)
    ssp-excerpt.md
    control-map.md           # AC, IA, AU, CM -> implementation -> evidence path
    poam.md                  # or poam.csv
    deviations.md            # STIG settings skipped and why
  windows/
    README.md                # DC build steps, GPO approach, SCC usage
    gpo/                     # exported GPO reports (HTML), not backups with secrets
  linux/
    README.md                # domain join, OpenSCAP commands, content version used
    remediation/             # reviewed remediation script or playbook excerpts
  wazuh/
    README.md                # install notes, agent enrollment, sample alerts
  aws/
    README.md                # guardrail steps taken, field-to-control mapping
    iam_evidence.py
    requirements.txt
  evidence/
    scans/
      windows/               # SCC baseline and rescan, CKL/CKLB
      linux/                 # OpenSCAP results.xml and report.html, baseline and rescan
    wazuh/                   # alert screenshots per Kali test
    aws/                     # JSON output, Config and Security Hub screenshots
    screenshots/
  notes/
    build-log.md
```

Tip: name evidence files like `2026-11-18_dc01_scc_baseline.html` so dates line up with the build log and the POA&M.

## Sources

- VMware Workstation Pro free, no license key: https://techdocs.broadcom.com/us/en/vmware-cis/desktop-hypervisors/workstation-pro/26H1/release-notes/vmware-workstation-pro-26h1-release-notes.html
- Broadcom free download steps: https://knowledge.broadcom.com/external/article/397417/downloading-free-software-from-the-broad.html
- Windows Server 2025 evaluation (180 days, activate within 10 days): https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2025
- Wazuh quickstart (all-in-one install, disable repo after install): https://documentation.wazuh.com/current/quickstart.html
- DoD Cyber Exchange STIG and SCAP downloads (SCC, STIG Viewer, STIGs, GPO package): https://public.cyber.mil/stigs/downloads/
- ComplianceAsCode Ubuntu 24.04 STIG profile discussion: https://github.com/ComplianceAsCode/content/issues/14714
