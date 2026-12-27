# FinScope

[Open the calculator](https://hardikshivhare39.github.io/FinScope/) · [Report a problem](https://github.com/hardikshivhare39/FinScope/issues)

FinScope is a small financial analysis lab for students. Compare two years, break down return on equity and explore how a discount rate changes an estimate of business value. The example company is fictional.

## Try it in two minutes

1. On **Overview**, change latest net profit from 150 to 125. Revenue has risen by 25%, but net margin now stays at 10%.
2. Select **DuPont ROE**. With average equity of 450, the revised return should be 27.78%. Reset the sample to restore 33.33%.
3. On **DCF valuation**, choose a higher WACC in the sensitivity table while keeping perpetual growth fixed. With positive cash flows, the estimated value falls.

## Use your own data

Download the CSV template under the accounts table. Keep the first nine rows and three columns in order. Open it in Excel, enter plain numbers in columns B and C, then save as UTF-8 CSV or a single-sheet XLSX. Import replaces both periods after confirmation. The importer reads A1:C9 from the standard first worksheet, ignores derived rows and rejects formulas in that range. Use CSV if your browser lacks raw DEFLATE support. Limit files to 1 MB.

Use ₹ lakh throughout. Average assets and average equity are the means of the opening and closing balances for each year. Assets, liabilities, debt and revenue should be non-negative. Only net profit and equity can be negative. DCF inputs are separate from these accounts.

**Save CSV** exports the accounts and all ratios from either comparison tab. In the valuation tab it exports the assumptions, cash flows and sensitivity table for review. Only the accounts export can be imported. **Print / PDF** prints the active view through your browser.

## Calculation notes

| Measure | Calculation | Prior | Latest |
|---|---|---:|---:|
| Net margin | Net profit / sales | 10% | 12% |
| Current ratio | Current assets / current liabilities | 1.75× | 1.75× |
| Debt to equity | Debt / closing equity | 0.60× | 0.42× |
| Working capital | Current assets less current liabilities | 150 | 180 |
| Turnover | Sales / average assets | 1.25× | 1.25× |
| Equity multiplier | Average assets / average equity | 2.22× | 2.22× |
| ROE | Margin × turnover × equity multiplier | 27.78% | 33.33% |

Ratios use unrounded inputs. A non-positive denominator gives a dash. Direct ROE uses net profit divided by average equity and is available even when the full decomposition is undefined.

The five-year DCF discounts year-end free cash flow to the firm at WACC. Terminal value at year five equals year six cash flow divided by the difference between WACC and perpetual growth. Both rates are expressed as decimals in the calculation. WACC must exceed perpetual growth. The simple equity bridge adds excess cash and subtracts debt, assuming no other claims. Divide by shares in lakh for rupees per share. A negative model value indicates a shortfall. This teaching example is sensitive to assumptions and provides no investment recommendation.

[Background on free cash flow valuation from CFA Institute](https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/free-cash-flow-valuation)

## Local use and contributions

Open index.html in a modern browser. The application uses no external scripts, analytics or build process. Data is processed locally and edits are lost on reload. Use fictional inputs when filing public issues. Include your browser, steps, expected result and actual result. For a calculation change, include a test case and check that the app still works offline.

MIT license. See LICENSE in this repository.
