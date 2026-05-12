# Burberry Treasury: Financial Flexibility Reserve Portfolio

This repository contains a quantitative framework and portfolio optimization model designed for **Burberry Group plc** as part of a corporate treasury mandate. The project constructs a **£400 million financial flexibility reserve** aimed at capital preservation, liquidity maintenance, and strategic risk management during the company's "Burberry Forward" turnaround phase.

## Project Overview
In light of Burberry’s FY2024/25 performance (Revenue: £2,461m; Cash: £708m), this project develops a moderately conservative investment strategy. The portfolio balances the need for immediate liquidity (to meet a £300m bond maturity in September 2025) with the objective of generating a sensible yield on strategic cash.

**Core Objectives:**
- **Capital Preservation:** High-quality investment-grade holdings (BBB- to AA).

- **Liquidity:** Significant allocation to same-day and T+2 settlement assets.

- **Risk Mitigation:** Minimal duration and FX risk (all assets are GBP-denominated or GBP-hedged).

- **Strategic Alignment:** Integration of ESG-screened instruments to reflect Burberry's sustainability commitments.

----------------------------------------------

## Methodology

**1. Global Minimum Variance Portfolio (GMVP)**
The portfolio weights were determined using a **GMVP** approach to minimize total portfolio risk rather than maximizing returns.

- **Covariance Estimation:** Instead of simple historical covariance, the model utilizes an **Exponentially Weighted Moving Average (EWMA)**.
- **Decay Factor:** A **60-day span** was applied to prioritize recent market volatility (Q1 2025 – Q2 2026), ensuring the model is responsive to the latest interest rate environments.

**2. Interest Rate Sensitivity (Stress Testing)**
The repository includes an **Ordinary Least Squares (OLS)** regression analysis to calculate the sensitivity of each asset to the **SONIA** (Sterling Overnight Index Average) rate.
- **Dependent Variable ($Y$):** Asset Monthly Returns.
- **Independent Variable ($X$):** Monthly Absolute Differences in SONIA.
- **Output:** Estimated portfolio impact for parallel shifts in the yield curve (e.g., ±100bps).

-------------------------------------------------

## Final Allocation Summary

Asset | Ticker | Weight | Amount | Role
----- | ------ | ------ | ------ | ------
**HSBC Sterling ESG Liquidity Fund** | `0P0001MN1F.L` | **60.41%** | £242m | Liquidity & ESG Alignment
**iShares UK Gilts 0-5yr UCITS ETF** | `IGLS.L` | **28.46%** | £114m | Government-backed Stability
**iShares € Corp Bond 1-5yr (GBP Hedged)** | `IE1G.L` | **11.12%** | £44m | Yield Enhancement (Hedged)

**Portfolio Expected Metrics:**
- **Annualized Return:** 5.02%
- **Annualized Volatility:** 1.17%
- **SONIA Sensitivity:** -0.83% decline per 100bps rate increase.

---------------------------------------------------

**Disclaimer:** *This project was developed for academic purposes as a treasury management simulation. It does not constitute financial advice.*