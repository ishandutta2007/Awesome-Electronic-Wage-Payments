<p align="center">
  <img src="assets/banner.svg" alt="Awesome Electronic Wage Payments Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Updated-December%202026-blue.svg?style=flat-square" alt="Last Updated" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 💸 Awesome Electronic Wage Payments

> **Curated List of Electronic Wage Payment Platforms, Earned Wage Access (EWA) SaaS & Open-Source Payroll Infrastructure**  
> *Focused on Digital Payroll Disbursements, Earned Wage Access (EWA), Paycard Issuing, ACH/FedNow/SEPA/ISO 20022/UPI Clearing & Double-Entry Wage Ledgers*  
> **Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Electronic Wage Payments**. These platforms and engines replace paper paychecks with instant electronic wage disbursements—uniting payroll gross-to-net calculation engines, Earned Wage Access (EWA) accrual tracking, reloadable debit paycards, real-time bank transfer rails (ACH, FedNow, RTP, SEPA, UPI), double-entry financial ledgers, and automated tax/garnishment reconciliation.

**Open-source emphasis**: This list includes major active open-source projects for self-hosting strictly serializable double-entry payment ledgers (TigerBeetle, Formance, Blnk), open-source HR/payroll & timekeeping suites (Frappe HRMS, Horilla, Kimai), payment switches & core banking engines (Hyperswitch, Apache Fineract, Mojaloop, jPOS), and SEPA/ISO 20022 file generators—ideal for fintech engineers, HR/payroll architects, embedded finance builders, and payment infrastructure teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🏢 SaaS / Hosted Platforms](#-saas--hosted-platforms)
- [💻 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#%EF%B8%8F-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Earned Wage Access (EWA) & Electronic Wage Payments** market is estimated at **$9.08 billion to $12.64 billion in 2026** (up from ~$7.83B–$9.3B in 2025), driven by employer adoption of on-demand pay for workforce retention and real-time payment rails like FedNow. The sector is **moderately fragmented**: over 100+ active EWA, paycard, and D2C vendors compete across diverse regional regulations and business models, though enterprise market share is increasingly concentrated among a handful of well-capitalized category leaders (e.g., ADP, One@Work, DailyPay, Payactiv).

---

## 🏢 SaaS / Hosted Platforms

*(Sorted descending by company size — market cap, valuation, revenue, or total funding)*

| Product | Description | Company Size (Revenue / Valuation) | Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[ADP SmartCompliance for Wage Payments & Wisely](https://adp.com)** | Enterprise wage payment compliance and digital disbursement suite managing direct deposit, Wisely reloadable paycards, electronic pay statements, and multi-state paycard regulatory compliance. | ~$100B–$120B market cap; $21.95B FY2026 revenue | $0 monthly maintenance fee for Wisely cardholders ($3.50 out-of-network ATM, $3.95–$5.95 cash reload); enterprise SmartCompliance requires a per-employee quote. | Free forever for Wisely cardholders ($0/mo maintenance, $0 in-network ATM withdrawals); no self-serve free trial for SmartCompliance. |
| **[One@Work (formerly Even)](https://one.app)** | Employer-sponsored financial wellness and on-demand pay solution offering real-time net earnings visibility, Instapay transfers, and automated savings budgeting. | $4B valuation; >$200M run-rate revenue | $0/mo maintenance fee; $0 Instapay fee when employer-sponsored; ~1.75% ($0.25 min) for instant external debit transfers. | Free forever for eligible employees (budgeting, savings, and employer-sponsored Instapay), subject to employer plan and state limits. |
| **[Rain](https://rainus.com)** | Employer-integrated Earned Wage Access SaaS connecting to HRIS and time-and-attendance platforms to calculate real-time accrued earnings and disburse wages on demand. | $1.95B valuation ($338M+ total funding) | $0 for employers; ~$3.00 per instant transfer for employees. | Free forever for employers ($0 software/setup); employees get free standard ACH transfers (1–3 days) and no-fee Rain Visa debit card payouts. |
| **[DailyPay](https://dailypay.com)** | Enterprise on-demand pay platform integrating with employer timekeeping and payroll systems so workers can transfer accrued net wages immediately to any bank account or debit card. | ~$1.75B–$1.8B valuation; ~$235M est. revenue | $0 for employers; up to $3.49 flat fee per instant transfer for employees. | Free forever for employers ($0 software/setup) and free standard ACH transfers (1–3 business days) or DailyPay Visa Prepaid Card loads for employees. |
| **[rapid! PayCard (by Green Dot)](https://rapidpaycard.com)** | Comprehensive corporate paycard and electronic wage disbursement program offering instant payroll funding, reloadable Visa/Mastercard accounts, and paperless onboarding. | ~$615M–$667M market cap; $2.08B FY2025 revenue (Green Dot Corp.) | $0 for employers; cardholder fees include ~$0.50/PIN purchase (or $2.99/mo unlimited), ~$1.50 out-of-network ATM/ACH, $1.00 card-to-card. | Free forever for employers ($0 setup/materials); cardholders get $0/mo maintenance, free signature POS, and 1 free over-the-counter withdrawal per pay period. |
| **[Payactiv](https://payactiv.com)** | Financial wellness and Earned Wage Access platform providing instant electronic wage disbursements, Visa payroll cards, bill pay, and automated payroll settlement. | >$500M valuation; ~$55M–$60M est. revenue | $0 for employers; $2.49–$3.49 per instant transfer (capped around $5–$8/mo) without qualifying direct deposit. | Free forever for employers ($0); free real-time Payactiv Visa Card transfers with $200+/pay-period direct deposit, plus free standard ACH (1–3 days). |
| **[EarnIn](https://earnin.com)** | Mobile Earned Wage Access and cash-flow platform enabling hourly and salaried workers to access earned wages prior to scheduled paydays with real-time balance alerts. | ~$300M total funding; ~$94M est. annual revenue | $0 mandatory monthly fee; optional Lightning Speed instant transfers start at $3.99–$8.99/tx ($2.99 for Early Pay), plus optional voluntary tips. | Free forever with $0/mo subscription and free standard ACH (1–2 days); Cash Out capped at $150–$200/day and $1,000/pay period. |
| **[Branch](https://branchapp.com)** | Workforce payments platform delivering free instant electronic wage payouts, digital wallets, physical/virtual Mastercard paycards, and automated tip disbursements. | $75M Series C (Addition, General Atlantic) | $0 for employers; ~2% ($2.99–$4.99) for instant external debit card transfers; $2.00 out-of-network ATM fee. | Free forever for employers ($0) and workers ($0/mo Branch Wallet, free instant wage pushes onto Branch Wallet, free standard ACH, 8 free Allpoint ATM withdrawals/mo). |
| **[Clair](https://getclair.com)** | Embedded Earned Wage Access API and digital banking infrastructure enabling payroll, HR, and shift-scheduling apps to offer instant wage advances and Mastercard debit cards. | ~$68M–$69M total funding (Thrive Capital, Upfront Ventures) | $0 for employers; $4.99 per instant transfer to an external debit card or bank account. | Free forever for employers ($0) and employees using standard ACH transfers (1–3 business days) or the Clair Spending Account. |
| **[Instant Financial](https://instant.co)** | Electronic wage disbursement and paycard platform designed for hospitality, retail, and gig enterprises to deliver fee-free daily pay and digital tips immediately after shifts. | Series A+ venture-backed (TTV Capital) | $0 for employers; ~$3.50 for fast external bank/push-to-debit transfers (within 30 min). | Free forever for employers ($0) and employees using the Instant Visa Card ($0/mo, free MoneyPass ATMs) or standard ACH (1–2 days). |

---

## 💻 Open-Source GitHub Projects

*(Sorted descending by GitHub Stars_Count)*

- **[Metabase](https://github.com/metabase/metabase)** <a href="https://github.com/metabase/metabase/stargazers"><img src="https://img.shields.io/github/stars/metabase/metabase?style=social&color=white" alt="GitHub_Stars"/></a>  
  User-friendly open-source BI and analytics workspace enabling finance and payroll ops teams to audit disbursement batches, paycard loads, and ledger reconciliation exceptions.

- **[Hyperswitch (Juspay)](https://github.com/juspay/hyperswitch)** <a href="https://github.com/juspay/hyperswitch/stargazers"><img src="https://img.shields.io/github/stars/juspay/hyperswitch?style=social&color=white" alt="GitHub_Stars"/></a>  
  Fast, modular open-source payments switch written in Rust providing unified payout APIs, instant bank/push-to-card/UPI routing, and multi-processor reconciliation.

- **[Temporal](https://github.com/temporalio/temporal)** <a href="https://github.com/temporalio/temporal/stargazers"><img src="https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white" alt="GitHub_Stars"/></a>  
  Durable execution workflow engine widely used in fintech to guarantee idempotent, exactly-once electronic wage disbursements and multi-day payroll settlement sagas.

- **[Ory Hydra](https://github.com/ory/hydra)** <a href="https://github.com/ory/hydra/stargazers"><img src="https://img.shields.io/github/stars/ory/hydra/stargazers?style=social&color=white" alt="GitHub_Stars"/></a>  
  Cloud-native open-source OAuth2 and OpenID Connect identity infrastructure for securing worker mobile paycard and wage-access apps.

- **[TigerBeetle](https://github.com/tigerbeetle/tigerbeetle)** <a href="https://github.com/tigerbeetle/tigerbeetle/stargazers"><img src="https://img.shields.io/github/stars/tigerbeetle/tigerbeetle?style=social&color=white" alt="GitHub_Stars"/></a>  
  Mission-critical, distributed financial accounting database engineered in Zig for ultra-high-throughput, strictly serializable double-entry debit/credit transfers, accrued wage holds, and paycard balances.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** <a href="https://github.com/open-policy-agent/opa/stargazers"><img src="https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white" alt="GitHub_Stars"/></a>  
  CNCF declarative policy-as-code engine used to enforce dynamic wage-access guardrails (e.g., max 50% accrued net-wage cap, minimum tenure, cooling-off periods, and velocity limits).

- **[OpenBao](https://github.com/openbao/openbao)** <a href="https://github.com/openbao/openbao/stargazers"><img src="https://img.shields.io/github/stars/openbao/openbao?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source secrets management and encryption engine used to tokenize sensitive bank routing numbers, paycard PAN/CVV numbers, and bank SFTP/HSM keys.

- **[Frappe HRMS](https://github.com/frappe/hrms)** <a href="https://github.com/frappe/hrms/stargazers"><img src="https://img.shields.io/github/stars/frappe/hrms?style=social&color=white" alt="GitHub_Stars"/></a>  
  Full-featured open-source HR and payroll management suite supporting salary structures, tax/deduction rules, attendance-linked wage calculations, and bank disbursement exports.

- **[Kill Bill](https://github.com/killbill/killbill)** <a href="https://github.com/killbill/killbill/stargazers"><img src="https://img.shields.io/github/stars/killbill/killbill?style=social&color=white" alt="GitHub_Stars"/></a>  
  Battle-tested open-source billing and payments platform supporting automated payment runs, account credits, and plugin-based bank/card processor connectors.

- **[Kimai](https://github.com/kimai/kimai)** <a href="https://github.com/kimai/kimai/stargazers"><img src="https://img.shields.io/github/stars/kimai/kimai?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source time-tracking application for hourly shift logging, timesheet approvals, and wage-accrual data feeds into EWA and payroll engines.

- **[hledger](https://github.com/simonmichael/hledger)** <a href="https://github.com/simonmichael/hledger/stargazers"><img src="https://img.shields.io/github/stars/simonmichael/hledger?style=social&color=white" alt="GitHub_Stars"/></a>  
  Plain-text double-entry accounting tool ideal for prototyping and auditing wage advance-to-payroll settlement journal entries.

- **[Apache Fineract](https://github.com/apache/fineract)** <a href="https://github.com/apache/fineract/stargazers"><img src="https://img.shields.io/github/stars/apache/fineract?style=social&color=white" alt="GitHub_Stars"/></a>  
  Enterprise-grade open-source core banking platform supporting deposit accounts, reloadable worker wallets/paycards, automated batch disbursements, and double-entry general ledgering.

- **[Horilla](https://github.com/horilla-opensource/horilla)** <a href="https://github.com/horilla-opensource/horilla/stargazers"><img src="https://img.shields.io/github/stars/horilla-opensource/horilla?style=social&color=white" alt="GitHub_Stars"/></a>  
  Modern open-source HRMS and payroll software built with Django, featuring attendance tracking, leave management, and automated payslip generation.

- **[Formance Ledger (Numary)](https://github.com/formancehq/ledger)** <a href="https://github.com/formancehq/ledger/stargazers"><img src="https://img.shields.io/github/stars/formancehq/ledger?style=social&color=white" alt="GitHub_Stars"/></a>  
  Programmable, open-source double-entry financial ledger and payment orchestration engine written in Go for tracking multi-currency worker wallets, wage accruals, and payroll clawbacks.

- **[jPOS](https://github.com/jpos/jPOS)** <a href="https://github.com/jpos/jPOS/stargazers"><img src="https://img.shields.io/github/stars/jpos/jPOS?style=social&color=white" alt="GitHub_Stars"/></a>  
  Enterprise-grade open-source ISO-8583 financial transaction switch and card-processing framework used in paycard issuing and ATM/POS authorization routing.

- **[Blnk](https://github.com/blnkfinance/blnk)** <a href="https://github.com/blnkfinance/blnk/stargazers"><img src="https://img.shields.io/github/stars/blnkfinance/blnk?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source financial ledger backend built in Go providing double-entry accounting, escrow/holding balances, automated bank reconciliation, and webhook notifications for fintech apps.

- **[Mojaloop](https://github.com/mojaloop/mojaloop)** <a href="https://github.com/mojaloop/mojaloop/stargazers"><img src="https://img.shields.io/github/stars/mojaloop/mojaloop?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source real-time interoperable payment switch engineered for instant push-payment clearing, settlement, and mobile wallet wage disbursements across financial institutions.

- **[Mifos X (OpenMF)](https://github.com/openMF/community-app)** <a href="https://github.com/openMF/community-app/stargazers"><img src="https://img.shields.io/github/stars/openMF/community-app?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source digital financial services web application built on Apache Fineract for managing worker savings accounts, micro-advances, and card wallets.

- **[SEPA XML Generator (`python-sepaxml`)](https://github.com/raphaelm/python-sepaxml)** <a href="https://github.com/raphaelm/python-sepaxml/stargazers"><img src="https://img.shields.io/github/stars/raphaelm/python-sepaxml?style=social&color=white" alt="GitHub_Stars"/></a>  
  Lightweight open-source Python library for generating valid SEPA Credit Transfer (`pain.001.001.03`) electronic wage batch files.

---

## 🤝 How to Contribute

1. Fork this repository.
2. Add or update an entry in the appropriate section (keeping SaaS companies sorted by size and open-source repos sorted by GitHub_Stars).
3. Open a Pull Request with a brief factual description and official links.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Electronic-Wage-Payments&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Electronic-Wage-Payments&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Electronic Wage Payments**! If you found this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new projects
- 📢 **Share** it with your fintech, payroll, or engineering network
- ☕ **Buy me a coffee / Sponsor** on [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

This repository is for informational and educational purposes only. Pricing, valuations, and feature sets change frequently; always verify terms directly with each vendor or project before making architectural or financial decisions.
