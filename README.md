# Government Bond Portfolio: Valuation, Stress Testing & VaR

A dynamic fixed-income market risk model built in **Advanced Excel** for a **₹550 Crore Indian Government Securities (G-Sec) portfolio** spanning 5 bonds (2031–2056 maturities).

## Key Metrics & Results
- **Pricing Accuracy:** Validated within **₹0.006 per ₹100** against traded market prices.
- **Interest Rate Risk:** Modified Duration of **6.98 years** and portfolio **DV01 of ₹0.38 Cr/bp**.
- **Stress Testing:** Parallel yield-curve shock analysis (±50, ±100, ±200 bps); quantified a **-6.6% portfolio impact** at +100 bps.
- **Tail Risk (1-Day Historical):**
  - **95% VaR:** ₹2.0 Cr
  - **99% VaR:** ₹3.4 Cr
  - **99% Expected Shortfall (ES):** ₹4.8 Cr

## Methodology
1. **Bond Valuation:** Clean and dirty pricing using market yields and accrued interest calculations.
2. **Duration & Convexity:** Macaulay Duration, Modified Duration, Convexity, and DV01 per bond and at the portfolio level.
3. **Scenario & Stress Testing:** Instant repricing across parallel yield shifts.
4. **Historical Simulation:** Non-parametric 1-day VaR and Expected Shortfall to capture tail risk beyond standard VaR.

## Disclaimer
Built for educational, academic, and quantitative risk-modeling purposes only. Not investment advice.
