# Indian Government Bond Portfolio: Valuation, Stress Testing & VaR

A dynamic, formula-only **Treasury & Market Risk Excel model** (`Treasury_Market_Risk_Model.xlsx`) valuing a hypothetical **₹550.0 Cr Indian Government Securities (G-Sec) portfolio** using real market data as of **09-Oct-2026** (CCIL & Investing.com).

## Headline Results (Valuation Date: 09-Oct-2026)
- **Face Value Held:** ₹550.0 Cr | **Market Value (Dirty):** ₹545.31 Cr
- **Interest Rate Risk:** Modified Duration **6.98 yrs** | **DV01: ₹0.381 Cr/bp**
- **Parallel Rate Shocks:** `-100 bp` → **+₹40.36 Cr (+7.40%)** | `+100 bp` → **-₹36.03 Cr (-6.61%)**
- **1-Day Historical VaR (267 scenarios):** 95% **₹2.00 Cr** | 99% **₹3.36 Cr**
- **1-Day Expected Shortfall:** 95% **₹2.92 Cr** | 99% **₹4.76 Cr**

## Portfolio Composition
| Security | ISIN | Maturity | Coupon | YTM | Face Held (₹ Cr) | Mod. Duration (yrs) | DV01 (₹ Cr/bp) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| 6.36% GS 2031 | IN0020250141 | 16-Feb-2031 | 6.36% | 6.968% | 100.0 | 3.70 | 0.0365 |
| 7.10% GS 2034 | IN0020240019 | 08-Apr-2034 | 7.10% | 7.249% | 150.0 | 5.72 | 0.0851 |
| 6.94% GS 2036 | IN0020260025 | 11-May-2036 | 6.94% | 7.286% | 120.0 | 6.68 | 0.0806 |
| 7.06% GS 2041 | IN0020260041 | 27-Jul-2041 | 7.06% | 7.483% | 100.0 | 8.84 | 0.0863 |
| 7.63% GS 2056 | IN0020260082 | 15-Sep-2056 | 7.63% | 7.711% | 80.0 | 11.58 | 0.0923 |
| **Total / Portfolio** | | | | | **550.0** | **6.98** | **0.3808** |

## Workbook Structure
- **README & Assumptions:** Source log, conventions (30/360, semi-annual coupons), and shock list.
- **Portfolio & CashFlows:** Clean/dirty pricing, accrued interest, duration, convexity, and DV01.
- **Stress:** Exact repricing vs. duration-only and duration+convexity approximations (`-200` to `+200 bp`).
- **Yield_History & VaR_ES:** 267 daily yield changes (Oct 2025 – Oct 2026) and historical simulation VaR/ES.
- **Checks & Dashboard:** Automated validation against Excel `PRICE`/`DURATION`/`MDURATION` functions and CCIL traded prices (all within ₹0.006/100).

## Files Included
- `Treasury_Market_Risk_Model.xlsx` — Full dynamic Excel model (formulas only, no macros).
- `Indian Government Bond Portfolio Project Report.pdf` — 6-page methodology and findings report.

## Disclaimer
The bonds, coupons, maturities, prices, and yields are real market data; the portfolio holdings are hypothetical for educational and quantitative risk-modeling purposes only. Not investment advice.
```[cite: 7, 8, 9, 10, 11, 12]

Once you upload the `.xlsx` and `.pdf`, this repo is completely done! Let me know when you're ready to move on to the **Multi-Asset Portfolio** project.
