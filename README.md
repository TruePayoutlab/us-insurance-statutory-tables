# US Insurance Statutory Reference Tables (2026–2027)

Open-source, machine-readable JSON & CSV datasets covering all **50 US states + District of Columbia** for consumer auto insurance claims and Affordable Care Act (ACA) health insurance subsidy cliff thresholds.

Interactive browser calculators powered by these tables (100% free, zero email walls):
- **2026–2027 ACA 400% FPL Subsidy Cliff & MAGI Rescue Simulator:** https://truepayoutlab.com/aca-subsidy-cliff/
- **COBRA vs. ACA Layoff Survival Comparator:** https://truepayoutlab.com/cobra-vs-aca/
- **50-State Auto Diminished Value (17c vs. Market) Calculator:** https://truepayoutlab.com/diminished-value/
- **50-State Total Loss Threshold, Sales Tax & GAP Simulator:** https://truepayoutlab.com/total-loss/

---

## Included Datasets

| File | Format | Contents |
| :--- | :--- | :--- |
| [`data/us-states-insurance-rules-2026.json`](data/us-states-insurance-rules-2026.json) | JSON | All 50 states + DC: Auto Total Loss Threshold (`%` vs. Total Loss Formula), baseline sales tax, Diminished Value 1st/3rd-party eligibility & statutes of limitations, official ACA exchange names, Medicaid expansion status, and approximate max weekly UI benefits. |
| [`data/us-states-insurance-rules-2026.csv`](data/us-states-insurance-rules-2026.csv) | CSV | Flat spreadsheet-ready version of the 51-jurisdiction statutory dataset. |
| [`data/us-aca-fpl-400-cliff-2026-2027.json`](data/us-aca-fpl-400-cliff-2026-2027.json) | JSON | 2026 & 2027 HHS Federal Poverty Guidelines (Lower 48, Alaska, Hawaii), exact 400% FPL cliff cutoffs, and IRS HSA / Traditional IRA / 401(k) pre-tax MAGI reduction limits. |

---

## Quick Reference: 2027 ACA 400% FPL Hard Cliff (Lower 48 States)

| Household Size | 2026 Plan Year (400% FPL) | 2027 Plan Year (400% FPL) | 2027 Alaska | 2027 Hawaii |
| :--- | :---: | :---: | :---: | :---: |
| **1 Person** | $62,600 | **$63,840** | $79,800 | $73,440 |
| **2 People** | $84,600 | **$86,560** | $108,200 | $99,560 |
| **3 People** | $106,600 | **$109,280** | $136,600 | $125,680 |
| **4 People** | $128,600 | **$132,000** | $165,000 | $151,800 |

Run state-specific calculations (e.g., [California Covered California](https://truepayoutlab.com/aca-subsidy-cliff/california/), [Minnesota MNsure](https://truepayoutlab.com/aca-subsidy-cliff/minnesota/), [Texas HealthCare.gov](https://truepayoutlab.com/aca-subsidy-cliff/texas/)) on [TruePayoutLab](https://truepayoutlab.com/).

---

## Disclaimer & License

These datasets are provided for **informational and educational modeling purposes only** and do not constitute legal, tax, or insurance advice. Verify final statutory figures with your state Department of Insurance, state exchange, or licensed CPA/attorney.

Licensed under the [MIT License](LICENSE). Maintained by [TruePayoutLab](https://truepayoutlab.com/).
