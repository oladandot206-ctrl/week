# Mediroza General Hospital — Penetration Test (Networkwalks Week 4 Capstone)

**Pentester:** Olanipekun Daniel Dayo (Wick) — B083-Networkwalks
**Engagement type:** Full black-box penetration test
**Target:** `https://medirozahospital.com` (training environment, authorised by Networkwalks)
**Status:** All three milestones completed — authentication bypass achieved, all 3 confidential patient PDF lab reports retrieved and decrypted, and critical HR/shareholder data exposure confirmed.

> This engagement was conducted in a controlled lab environment under written authorisation from Networkwalks for educational purposes only. All testing was limited to the assigned target. Full write-up: [`W4-PM-FINAL-Report-Daniel-Olanipekun-COMPLETE.docx`](./W4-PM-FINAL-Report-Daniel-Olanipekun-COMPLETE.docx).

---

## Summary

| Milestone | Objective | Result |
|---|---|---|
| **M1 — Initial Access** | Retrieve 3 confidential patient PDF lab reports | ✅ Bypassed authentication via SQL injection; retrieved all 3 reports |
| **M2 — Data Extraction** | Crack encryption on all 3 files | ✅ All 3 PDF passwords recovered via dictionary attack |
| **M3 — Critical Data Exposure** | Find staff salaries and shareholder details | ✅ Full HR/shareholder database exposed via unauthenticated backup download |

---

## 1. Reconnaissance & Directory Enumeration

A rate-limited `gobuster` scan (5 threads, 500ms delay, to avoid triggering the WAF) surfaced three directories of interest: `/old/`, `/staff/`, and `/patient/`.

![Gobuster directory enumeration](./screenshots/01-gobuster-directory-enum.png)
*Figure 1 — gobuster scan results showing `/old/`, `/staff/`, `/patient/`*

`/old/` had directory listing enabled, exposing a database backup file with no authentication required.

![Index of /old/](./screenshots/02-old-directory-listing.png)
*Figure 2 — `mediroza_db_backup_2019.sql` publicly listed and downloadable*

---

## 2. Critical Data Exposure (Milestone 3)

The exposed `mediroza_db_backup_2019.sql` file contained a full SQL dump of the hospital's internal HR database — `staff` and `shareholders` tables, with no exploitation required beyond direct, unauthenticated download.

![SQL backup header and staff schema](./screenshots/03-sql-backup-header-staff-schema.png)
*Figure 3 — Backup header, `staff` table schema, and opening staff records (salaries, national IDs, contact details)*

![Remaining staff records and shareholders schema](./screenshots/04-staff-table-remaining-rows.png)
*Figure 4 — Remaining staff records (employees 13–30) and `shareholders` table schema*

![Shareholders table](./screenshots/05-shareholders-table.png)
*Figure 5 — Full shareholder register: names, share percentages, shares held, share class*

This single file satisfies Milestone 3 in full: the monthly salary of all 30 hospital employees and the complete shareholder register.

---

## 3. Authentication Bypass — SQL Injection (Milestone 1)

The patient portal login form (`/patient/login.php`) was reviewed for input handling weaknesses.

![Patient portal login form](./screenshots/06-patient-portal-login-form.png)
*Figure 6 — Mediroza patient portal login form*

A single-quote probe in the username field returned a raw, unhandled MySQL syntax error — confirming unsanitised, concatenated SQL input.

![SQL injection error](./screenshots/07-sql-injection-error.png)
*Figure 7 — Unhandled MySQL syntax error confirming the injection point*

An automated `sqlmap` run against the same parameter was largely blocked by the LiteSpeed WAF (379 requests returned HTTP 403) — automated tooling is meaningfully hindered here, even though manual testing was not.

![sqlmap blocked by WAF](./screenshots/08-sqlmap-waf-blocking.png)
*Figure 8 — sqlmap run against the username parameter, blocked by the LiteSpeed WAF on 379 requests*

The following manually-crafted payload achieved a full authentication bypass:

```
Username: admin'-- -
Password: x
```

The trailing space after the SQL comment marker (`-- `) was the key detail — it successfully commented out the remainder of the password-check clause in the backend query.

![Authentication bypass success](./screenshots/09-auth-bypass-success.png)
*Figure 9 — Successful bypass: `portal.php` reached with no valid credentials, listing all 3 target reports (S. Dlamini, P. Reddy, E. Thompson)*

---

## 4. PDF Decryption (Milestone 2)

All three retrieved PDFs use PDF Standard Security Handler, encryption revision 3, 128-bit RC4. Hash extraction via `pdf2john` produced a malformed FileID field on this PDF structure, so `pdfcrack` was used instead — it parses the encryption dictionary directly rather than relying on a pre-extracted hash.

A dictionary attack against each file using `rockyou.txt` recovered all three passwords within minutes:

| File / Patient | Recovered Password |
|---|---|
| `patient_report_1.pdf` — Sipho Dlamini | `123456` |
| `patient_report_2.pdf` — Priya Reddy | `password` |
| `patient_report_3.pdf` — Emily Thompson | `!@#$%^&` |

![pdfcrack recovering report 1 password](./screenshots/10a-pdfcrack-report1-cracked.png)
*Figure 10a — `pdfcrack` recovering the password for `patient_report_1.pdf`*

![pdfcrack recovering reports 2 and 3 passwords](./screenshots/10b-pdfcrack-report2-3-cracked.png)
*Figure 10b — `pdfcrack` recovering the passwords for `patient_report_2.pdf` and `patient_report_3.pdf`*

None of the three passwords relate to the patient's name, date of birth, or Lab Reference number — all are common, weak, dictionary passwords, indicating the lab's PDF password-issuance process does not generate strong or unique per-patient credentials.

### Decrypted reports

![Decrypted report — Sipho Dlamini](./screenshots/11-decrypted-report-dlamini.png)
*Figure 11 — Decrypted Pathology Report, Sipho Dlamini*

![Decrypted report — Priya Reddy](./screenshots/12-decrypted-report-reddy.png)
*Figure 12 — Decrypted Pathology Report, Priya Reddy*

![Decrypted report — Emily Thompson](./screenshots/13-decrypted-report-thompson.png)
*Figure 13 — Decrypted Pathology Report, Emily Thompson*

---

## Tools Used

- `whois` / `nslookup` / `dnsrecon` — DNS and domain recon
- `wafw00f` — WAF detection
- `curl` — HTTP inspection and direct file retrieval
- `gobuster` — directory/file enumeration
- `sqlmap` — automated SQL injection confirmation
- Firefox — manual testing and exploitation
- `pdf2john` / `pdfcrack` — PDF encryption identification and password recovery
- John the Ripper + `rockyou.txt` — dictionary attacks

## Key Findings (see full report for risk ratings)

1. **Critical** — SQL injection authentication bypass on patient login (full unauthorised access to any patient's data)
2. **Critical** — Publicly exposed, unauthenticated HR/shareholder database backup
3. **High** — Weak, dictionary-crackable PDF passwords on confidential lab reports
4. **High** — Directory listing enabled on sensitive paths (`/old/`, `/staff/`)
5. **Medium** — Username enumeration on patient login
6. **Medium** — Possible exposed `.git` repository (403, exists but blocked)

Full remediation recommendations are in the [final report](./W4-PM-FINAL-Report-Daniel-Olanipekun-COMPLETE.docx).

---

## Disclaimer

This engagement was authorised in writing by Networkwalks against a designated training target only. All activity was conducted for education and research purposes, strictly within agreed scope (no social engineering, no denial-of-service, no testing outside scope). Unauthorised access to computer systems is a crime in most jurisdictions — do not run these techniques against any system you do not have explicit written permission to test.
