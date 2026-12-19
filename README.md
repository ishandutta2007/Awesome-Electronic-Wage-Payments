# Awesome-Electronic-Wage-Payments

## Top Electronic Wage Payments Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Digital Payroll Disbursements, Earned Wage Access (EWA), Paycard Issuing, ACH/SEPA/ISO 20022/UPI Clearing & Double-Entry Wage Ledgers*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Electronic Wage Payments**. These platforms and engines replace paper paychecks with instant electronic wage disbursements—uniting payroll gross-to-net calculation engines, Earned Wage Access (EWA) accrual tracking, reloadable debit paycards, real-time bank transfer rails (ACH, FedNow, RTP, SEPA, UPI), double-entry financial ledgers, and automated tax/garnishment reconciliation.



**Examples** include ADP SmartCompliance for Wage Payments (and Wisely), DailyPay, Payactiv, EarnIn, Rain, Branch, Clair, Even (One@Work), Instant Financial, and rapid! PayCard (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, strictly serializable double-entry payment ledgers (TigerBeetle, Formance, Blnk), open-source payroll & timekeeping suites (ERPNext HR, Horilla, Payroll Engine, Kimai), payment switches & core banking engines (Hyperswitch, Apache Fineract, Mojaloop, jPOS), and NACHA/ISO 20022 file generators — ideal for fintech engineers, HR/payroll architects, embedded finance builders, and payment infrastructure teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[ADP SmartCompliance for Wage Payments & Wisely](https://adp.com)** | Enterprise wage payment compliance and digital disbursement suite managing direct deposit, Wisely reloadable paycards, electronic pay statements, and multi-state paycard regulatory compliance. | $0 monthly maintenance fee for Wisely cardholders ($3.50 out-of-network ATM, $3.95–$5.95 cash reload); enterprise SmartCompliance requires a per-employee quote. | Free forever for Wisely cardholders ($0/mo maintenance, $0 in-network ATM withdrawals); no self-serve free trial for SmartCompliance. |
| **[DailyPay](https://dailypay.com)** | Enterprise on-demand pay platform integrating with employer timekeeping and payroll systems so workers can transfer accrued net wages immediately to any bank account or debit card. | $0 for employers; up to $3.49 flat fee per instant transfer for employees. | Free forever for employers ($0 software/setup) and free standard ACH transfers (1–3 business days) or DailyPay Visa Prepaid Card loads for employees. |
| **[Payactiv](https://payactiv.com)** | Financial wellness and Earned Wage Access platform providing instant electronic wage disbursements, Visa payroll cards, bill pay, and automated payroll settlement. | $0 for employers; $2.49–$3.49 per instant transfer (capped around $5–$8/mo) without qualifying direct deposit. | Free forever for employers ($0); free real-time Payactiv Visa Card transfers with $200+/pay-period direct deposit, plus free standard ACH (1–3 days). |
| **[EarnIn](https://earnin.com)** | Mobile Earned Wage Access and cash-flow platform enabling hourly and salaried workers to access earned wages prior to scheduled paydays with real-time balance alerts. | $0 mandatory monthly fee; optional Lightning Speed instant transfers start at $3.99–$8.99/tx ($2.99 for Early Pay), plus optional voluntary tips. | Free forever with $0/mo subscription and free standard ACH (1–2 days); Cash Out capped at $150–$200/day and $1,000/pay period. |
| **[Rain](https://rainus.com)** | Employer-integrated Earned Wage Access SaaS connecting to HRIS and time-and-attendance platforms to calculate real-time accrued earnings and disburse wages on demand. | $0 for employers; ~$3.00 per instant transfer for employees. | Free forever for employers ($0 software/setup); employees get free standard ACH transfers (1–3 days) and no-fee Rain Visa debit card payouts. |
| **[Branch](https://branchapp.com)** | Workforce payments platform delivering free instant electronic wage payouts, digital wallets, physical/virtual Mastercard paycards, and automated tip disbursements. | $0 for employers; ~2% ($2.99–$4.99) for instant external debit card transfers; $2.00 out-of-network ATM fee. | Free forever for employers ($0) and workers ($0/mo Branch Wallet, free instant wage pushes onto Branch Wallet, free standard ACH, 8 free Allpoint ATM withdrawals/mo). |
| **[Clair](https://getclair.com)** | Embedded Earned Wage Access API and digital banking infrastructure enabling payroll, HR, and shift-scheduling apps to offer instant wage advances and Mastercard debit cards. | $0 for employers; $4.99 per instant transfer to an external debit card or bank account. | Free forever for employers ($0) and employees using standard ACH transfers (1–3 business days) or the Clair Spending Account. |
| **[One@Work (formerly Even)](https://one.app)** | Employer-sponsored financial wellness and on-demand pay solution offering real-time net earnings visibility, Instapay transfers, and automated savings budgeting. | $0/mo maintenance fee; $0 Instapay fee when employer-sponsored; ~1.75% ($0.25 min) for instant external debit transfers. | Free forever for eligible employees (budgeting, savings, and employer-sponsored Instapay), subject to employer plan and state limits. |
| **[Instant Financial](https://instant.co)** | Electronic wage disbursement and paycard platform designed for hospitality, retail, and gig enterprises to deliver fee-free daily pay and digital tips immediately after shifts. | $0 for employers; ~$3.50 for fast external bank/push-to-debit transfers (within 30 min). | Free forever for employers ($0) and employees using the Instant Visa Card ($0/mo, free MoneyPass ATMs) or standard ACH (1–2 days). |
| **[rapid! PayCard (by Green Dot)](https://rapidpaycard.com)** | Comprehensive corporate paycard and electronic wage disbursement program offering instant payroll funding, reloadable Visa/Mastercard accounts, and paperless onboarding. | $0 for employers; cardholder fees include ~$0.50/PIN purchase (or $2.99/mo unlimited), ~$1.50 out-of-network ATM/ACH, $1.00 card-to-card. | Free forever for employers ($0 setup/materials); cardholders get $0/mo maintenance, free signature POS, and 1 free over-the-counter withdrawal per pay period. |



## Open-Source GitHub Projects



- **[TigerBeetle](https://github.com)**  

  Mission-critical, distributed financial accounting database engineered in Zig for ultra-high-throughput, strictly serializable double-entry debit/credit transfers, accrued wage holds, and paycard balances.



- **[Formance Ledger (Numary)](https://github.com)**  

  Programmable, open-source double-entry financial ledger and payment orchestration engine written in Go for tracking multi-currency worker wallets, wage accruals, and payroll clawbacks.



- **[Blnk](https://github.com)**  

  Open-source financial ledger backend built in Go providing double-entry accounting, escrow/holding balances, automated bank reconciliation, and webhook notifications for fintech apps.



- **[Apache Fineract](https://github.com)**  

  Enterprise-grade open-source core banking platform supporting deposit accounts, reloadable worker wallets/paycards, automated batch disbursements, and double-entry general ledgering.



- **[Midaz (Lerian Studio)](https://github.com)**  

  Cloud-native, open-source multi-asset financial ledger built in Go and Rust for high-concurrency payment clearing, multi-entity accounting, and real-time balance tracking.



- **[Hyperswitch (Juspay)](https://github.com)**  

  Fast, modular open-source payments switch written in Rust providing unified payout APIs, instant bank/push-to-card/UPI routing, and multi-processor reconciliation.



- **[Mojaloop](https://github.com)**  

  Open-source real-time interoperable payment switch engineered for instant push-payment clearing, settlement, and mobile wallet wage disbursements across financial institutions.



- **[jPOS](https://github.com)**  

  Industry-standard open-source ISO 8583 financial transaction processing framework in Java for building paycard authorization switches, ATM/POS gateways, and push-to-card processors.



- **[ERPNext (Frappe HR & Payroll)](https://github.com)**  

  Complete open-source HR, Time Attendance, and Payroll suite featuring shift check-ins, statutory tax/deduction structures, loan/advance recovery, and bank payment batch exports.



- **[Horilla HRMS & Payroll](https://github.com)**  

  Modern open-source Human Resource Management and Payroll system built on Python/Django offering attendance tracking, wage accrual calculations, and employee self-service portals.



- **[Payroll Engine (`payroll-engine`)](https://github.com)**  

  Extensible, open-source payroll calculation engine built in C#/.NET supporting country-agnostic wage rules, progressive tax/garnishment estimations, and auditable payrun history.



- **[Kimai](https://github.com)**  

  Open-source web-based time-tracking platform with REST APIs and webhooks for streaming real-time worked hours and hourly wage accruals into downstream disbursement engines.



- **[Moov `ach` (NACHA File Generator & Parser)](https://github.com)**  

  Industry-standard open-source Go library, CLI, and HTTP server for generating, validating, and batching Same-Day and Next-Day US NACHA ACH direct deposit and debit settlement files.



- **[Moov `iso20022` & `fednow`](https://github.com)**  

  Comprehensive open-source financial messaging libraries in Go for constructing ISO 20022 (`pain.001`, `pacs.008`) and real-time instant bank transfer payloads.



- **[Prowide ISO 20022](https://github.com)**  

  Open-source Java framework for parsing, building, and validating ISO 20022 MX instant payment and account statement reconciliation messages.



- **[Kill Bill](https://github.com)**  

  Battle-tested open-source billing and payments platform supporting automated payment runs, account credits, and plugin-based bank/card processor connectors.



- **[Temporal](https://github.com)**  

  Durable execution workflow engine widely used in fintech to guarantee idempotent, exactly-once electronic wage disbursements and multi-day payroll settlement sagas.



- **[Open Policy Agent (OPA)](https://github.com)**  

  CNCF declarative policy-as-code engine used to enforce dynamic wage-access guardrails (e.g., max 50% accrued net-wage cap, minimum tenure, cooling-off periods, and velocity limits).



- **[Vault / OpenBao](https://github.com)**  

  Open-source secrets management and encryption engine used to tokenize sensitive bank routing numbers, paycard PAN/CVV numbers, and bank SFTP/HSM keys.



- **[Metabase](https://github.com)**  

  User-friendly open-source BI and analytics workspace enabling finance and payroll ops teams to audit disbursement batches, paycard loads, and ledger reconciliation exceptions.



### Additional Strong Open-Source Options



- **[Mifos X (OpenMF)](https://github.com)** — Open-source digital financial services web application built on Apache Fineract for managing worker savings accounts, micro-advances, and card wallets.

- **[SEPA XML Generator (`sepaxml` in Python)](https://github.com)** — Lightweight open-source Python library for generating valid SEPA Credit Transfer (`pain.001.001.03`) electronic wage batch files.

- **[hledger & Beancount](https://github.com)** — Plain-text double-entry accounting tools ideal for prototyping and auditing wage advance-to-payroll settlement journal entries.

- **[Ory Hydra & Kratos](https://github.com)** — Cloud-native open-source identity, OAuth2, and MFA infrastructure for securing worker mobile paycard and wage-access apps.
