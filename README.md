# Apple Inc. (AAPL) – DCF Valuation Model

A 5-year discounted cash flow (DCF) model for Apple, built in Excel. It estimates what Apple's stock is worth today by projecting future cash flows and discounting them back to the present.

**Valuation date:** 27 March 2026 | **Units:** USD millions unless noted

---

## What this project does

- Projects Apple's revenue, margins and free cash flow for **FY26E–FY30E**
- Calculates the discount rate (**WACC**) using CAPM
- Estimates terminal value and converts enterprise value into **fair value per share**
- Compares fair value with the current market price
- Tests how the answer changes under different assumptions

## Workbook structure

| Sheet | What it contains |
|---|---|
| **Executive Summary** | Fair value per share, upside/downside, enterprise value, valuation bridge, key assumptions and projection summary |
| **Data Sheet** | Apple's historical income statement, balance sheet and cash flow (FY2021–FY2025E) |
| **DCF Model** | Assumptions, WACC build-up, free cash flow, terminal value, scenario selector and sensitivity analysis |
| **Forecast Model** | Linked 3-statement forecast (income statement, balance sheet, cash flow) with editable drivers |

## Key assumptions

| Input | Value |
|---|---|
| Projection period | 5 years |
| WACC | ~11.2% |
| Terminal growth rate | 2.5% |
| Risk-free rate | 4.5% |
| Equity risk premium | 5.5% |
| Levered beta | 1.25 |
| Tax rate | ~15.6% |
| Revenue growth | Starts near 8.4% and tapers 1 point per year |
| EBITDA margin | ~32%, rising 10 bps a year |

## Methodology (in plain English)

1. **Forecast** revenue, costs and capex from historical trends.
2. **Free cash flow:** EBITDA less taxes, capex and working-capital changes.
3. **Discount** each year's cash flow to today's value using WACC.
4. **Terminal value:** estimate everything beyond year 5 using a 2.5% growth rate.
5. **Bridge to equity:** enterprise value less net debt = equity value.
6. **Per share:** equity value divided by shares outstanding.

## Scenarios and sensitivity

- **Three scenarios:** Base, Best and Worst. Switch them with the selector in the DCF Model sheet.
- **Sensitivity table:** shows how fair value moves with WACC and terminal growth.
- **Takeaway:** terminal value is a large share of enterprise value, so the result is very sensitive to these two inputs.

## How to use

1. Download `Apple_DCF_Forecast_Model.xlsx`.
2. Open it in Excel.
3. Change the **pale yellow** cells (key assumptions) or the scenario selector.
4. Everything else recalculates automatically.

**Colour key:** blue = hard-coded input, black = formula, green = link to another tab.

## Tools used

Microsoft Excel (formulas, linked sheets, scenario selector, sensitivity tables)

## Disclaimer

This is an educational project, not investment advice. Results depend on the assumptions used.

## Author

**Neel Rajeshirke**
M.S. Finance, UT Dallas
[linkedin.com/in/neelrajeshirke](https://linkedin.com/in/neelrajeshirke)
