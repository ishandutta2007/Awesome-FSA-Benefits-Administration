# Awesome-FSA-Benefits-Administration

## Top FSA Benefits Administration Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Healthcare & Dependent Care FSA Administration, Section 125 Cafeteria Plan Enrollments & Carryover/Grace-Period Rules, Itemized Receipt OCR & Medical Substantiation, Programmable Pre-Tax Benefit Ledgers, Payroll Deduction Sync & HIPAA-Compliant Archiving*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **FSA (Flexible Spending Account) Benefits Administration**. These benefits platforms, double-entry benefit ledgers, substantiation rules engines, and HRIS payroll suites automate pre-tax Healthcare FSA, Dependent Care FSA (DCFSA), and Limited-Purpose FSA programs—handling open-enrollment elections, IRS annual contribution caps, uniform coverage rule availability, itemized medical receipt OCR substantiation, grace-period/carryover expirations, and automated payroll deductions.



**Examples** include Gusto Flexible Spending Accounts (FSA), WEX Health, HealthEquity, Lively, Forma, Benepass, Flores & Associates, TASC, Navia Benefit Solutions, and Chard Snyder (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship open-source HRIS & employee benefit claim suites (Frappe HR, ERPNext Payroll & Tax Exemptions, Odoo Community HR & Expenses, Horilla HRMS, OrangeHRM), programmable double-entry FSA ledgers & vesting/expiration engines (Formance Ledger, Blnk, TigerBeetle), automated receipt OCR & Section 125 eligibility rules engines (Docling, PaddleOCR, GoRules ZEN), and HIPAA-ready PHI redaction, e-signatures, & archival stacks (Paperless-ngx, Microsoft Presidio, Documenso, Budibase/Appsmith) — ideal for People Ops leaders, benefits administrators, HRIS architects, payroll engineers, and FinTech/HRTech developers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Gusto Flexible Spending Accounts (FSA)](https://gusto.com)** | All-in-one HR, payroll, and benefits platform offering integrated Healthcare and Dependent Care FSAs with automatic payroll deductions, employee debit cards, and tax filing sync. | $49/mo + $6/employee/mo (Simple plan; single-state payroll) | No traditional free trial; free account setup & dashboard exploration until first payroll is run | ~$9.3B valuation ($1B+ TTM revenue) |
| **[HealthEquity](https://healthequity.com)** | Industry-leading consumer-directed benefits custodian and administrator managing Healthcare FSAs, Limited-Purpose FSAs, Dependent Care FSAs, HSAs, and automated substantiation workflows. | $2.50–$3.95/mo per account (individual HSA baseline); $1.95–$2.75/member/mo bundled employer PEPM | No free trial or free tier; guided sales demos only (regulated custodial accounts) | ~$8.2B–$8.4B market cap (~$1.36B–$1.39B TTM revenue) |
| **[WEX Health](https://wexinc.com)** | Enterprise consumer-directed healthcare and benefits administration cloud powering Healthcare FSAs, Dependent Care FSAs, HSAs, HRAs, COBRA, and commuter accounts for employers and TPAs. | $2.50/mo per account holder (consumer-direct baseline); custom PEPM/PPPM for enterprise | No free trial or free tier; sales-led live demos only | ~$5.7B–$6.2B market cap (~$10.7B EV; ~$2.88B TTM revenue) |
| **[Forma](https://joinforma.com)** | Flexible employee benefits platform uniting pre-tax Healthcare/Dependent Care FSAs, HSAs, and commuter accounts with customizable post-tax Lifestyle Spending Accounts (LSAs). | Quote-based enterprise PEPM (no public flat tier) | No free trial or free plan; free Benefits Value Assessment / ROI calculator & sales demo | ~$233M valuation (~$10M–$15M est. revenue; ~$57.6M–$85M raised) |
| **[Benepass](https://getbenepass.com)** | Card-first benefits platform combining pre-tax FSA, HSA, and commuter balances alongside post-tax perks on a single smart Visa card with automated merchant-category (IIAS/MCC) controls. | ~$15,000+/yr median mid-market spend (PEPM + platform fee) | No free trial or freemium tier; scheduled product demo only | ~$74.6M total funding ($40M Series B; $2M+ early rev, doubled) |
| **[Flores & Associates](https://flores247.com)** | Dedicated Third-Party Administrator (TPA) specializing in Section 125 Flexible Spending Accounts, HRAs, HSAs, COBRA administration, and compliant reimbursement processing. | Quote-based PPPM (per-participant-per-month) | No free trial or free tier; formal plan setup & sales consultation required | ~$53.1M–$53.2M est. annual revenue (PE-backed by The Vistria Group) |
| **[TASC (Total Administrative Services Corporation)](https://tasconline.com)** | Full-service employee benefits administrator delivering Universal Benefit Account (UBA) technology for Healthcare FSAs, Dependent Care FSAs, HRAs, and ERISA/COBRA compliance. | Base fee + PPPM; small-business compliance packages via TASCshop start at a few hundred $/yr | No traditional free trial; occasional waived setup fees or bundled onboarding promotions | Private TPA (80,000+ employers; billions in annual transactions) |
| **[Navia Benefit Solutions](https://naviabenefits.com)** | Comprehensive employee benefits administrator managing Section 125 cafeteria plans, FSAs, HSAs, HRAs, commuter transit benefits, and custom wellness stipends. | ~$1,000/yr flat (≤15 participants); ~$600/yr + $6/participant/yr + ~$5.00 PEPM (standard); $2.50–$5.50 PEPM (100+) | No self-service free trial; custom product demos and consultations only | Private PE-backed TPA (TA Associates & Shore Capital Partners) |
| **[Lively](https://livelyme.com)** | Modern, user-centric FSA, HSA, HRA, and Lifestyle Spending Account platform offering streamlined mobile receipt substantiation, automated payroll sync, and transparent employer reporting. | $0/mo for individual HSAs; per-participant/mo employer pricing for FSAs | $0/mo forever for individual HSA accounts (no maintenance/opening/closing fees); employer FSA via demo | Private VC-backed (exact valuation & revenue undisclosed) |
| **[Chard Snyder](https://chard-snyder.com)** | Specialized benefit plan administrator providing Healthcare and Dependent Care FSA administration, debit card substantiation, HRA/HSA accounts, and COBRA services. | Quote-based B2B (setup + monthly participant fees) | No free trial or free tier; custom quote & sales consultation required | Private TPA subsidiary (exact valuation & revenue undisclosed) |



## Open-Source GitHub Projects



- **[Frappe HR (`frappe/hrms` - Employee Benefit Application, Claim & Flexible Payroll)](https://github.com)**  

  Flagship 100% open-source HR and Payroll suite featuring dedicated **Employee Benefit Application** and **Employee Benefit Claim** workflows—supporting annual benefit election caps, pro-rata eligibility, tax-exempt allowance components, itemized receipt attachments, and automatic payroll integration.



- **[ERPNext (`frappe/erpnext` - Payroll Salary Structures & Tax Exemption Declarations)](https://github.com)**  

  Comprehensive open-source ERP pairing with Frappe HR to process pre-tax benefit deductions, medical/tax-exemption proof submissions, employee reimbursements, and double-entry General Ledger liability postings.



- **[Formance Ledger (`formancehq/ledger`)](https://github.com)**  

  Programmable open-source double-entry financial ledger written in Go featuring the Numscript DSL—ideal for modeling Healthcare FSA uniform-coverage front-loading, Dependent Care accrued-balance limits, and year-end carryover/forfeiture rules.



- **[Blnk (`jerry-enebeli/blnk`) & TigerBeetle (`tigerbeetle/tigerbeetle`)](https://github.com)**  

  High-performance open-source financial accounting engines written in Go and Zig enabling HRTech/FinTech teams to power real-time multi-pocket FSA participant balances, hold/release authorizations, and auditable claim ledgers.



- **[GoRules ZEN Engine (`gorules/zen`)](https://github.com)**  

  Ultra-fast open-source business rules engine written in Rust empowering benefits administrators to codify and evaluate IRS Section 125 eligible-expense rules, annual contribution caps, Qualifying Life Event (QLE) changes, and grace-period deadlines in sub-milliseconds.



- **[Docling (IBM Research `docling-project/docling`) & PaddleOCR (`PaddlePaddle/PaddleOCR`)](https://github.com)**  

  State-of-the-art open-source AI document and receipt OCR engines extracting provider names, dates of service, patient details, CPT/pharmacy line items, and out-of-pocket co-pay amounts from uploaded FSA substantiation receipts.



- **[Odoo Community Edition (`odoo/odoo` - HR, Expenses & Salary Attachments)](https://github.com)**  

  Modular open-source business suite uniting employee profiles, recurring pre-tax payroll salary attachments, medical/dependent care receipt submissions, and multi-tier HR approval workflows.



- **[Horilla HRMS (`horilla-opensource/horilla`) & OrangeHRM (`orangehrm/orangehrm`)](https://github.com)**  

  Modern, self-hosted open-source HRIS platforms built on Python/Django and PHP providing employee self-service portals, benefit allowance tracking, reimbursement workflows, and role-based HR administration.



- **[Paperless-ngx (`paperless-ngx/paperless-ngx`)](https://github.com)**  

  Self-hosted open-source document management system with Tesseract OCR, SHA-256 checksums, and ML auto-tagging—archiving Explanation of Benefits (EOBs), itemized medical receipts, and Dependent Care provider tax IDs for IRS audit defense.



- **[Microsoft Presidio (`microsoft/presidio`)](https://github.com)**  

  Open-source context-aware PII and Protected Health Information (PHI) detection and anonymization SDK safeguarding sensitive patient diagnoses, SSNs, and medical records across logs and analytics pipelines.



- **[Documenso (`documenso/documenso`) & DocuSeal (`docusealco/docuseal`)](https://github.com)**  

  Self-hostable open-source electronic signature platforms automating legally binding Section 125 Cafeteria Plan salary-reduction agreements, annual open-enrollment elections, and Qualifying Life Event (QLE) attestations.



- **[Formbricks (`formbricks/formbricks`) & SurveyJS (`surveyjs/survey-library`)](https://github.com)**  

  Modern open-source conditional form and intake engines ideal for building guided Open Enrollment election wizards, Dependent Care provider certifications, and Letter of Medical Necessity (LMN) intake flows.



- **[Budibase (`Budibase/budibase`) & Appsmith (`appsmithorg/appsmith`)](https://github.com)**  

  Leading open-source low-code internal app builders enabling People Ops teams to launch custom Employee FSA Participant Portals, mobile receipt-upload workflows, and TPA claim-adjudication queues over PostgreSQL.



- **[Grist (`gristlabs/grist-core`) & NocoDB (`nocodb/nocodb`)](https://github.com)**  

  Modern open-source relational spreadsheet-database hybrids widely used by benefits teams to run Section 125 nondiscrimination testing (Key Employee / HCE concentration checks), forfeiture reconciliations, and payroll census audits.



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Self-hostable workflow automation engine connecting employee FSA claim uploads to AI OCR substantiation (`Docling`), eligibility rules (`GoRules ZEN`), missing-receipt follow-up reminders, and payroll deduction syncs.



- **[Keycloak (`keycloak/keycloak`) & Authentik (`goauthentik/authentik`)](https://github.com)**
