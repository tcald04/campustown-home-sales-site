# College-town home sales
## What this site is for
A report on sale prices across the 18 cities and 11 campus areas in the College-town home sales dataset (35,442 rows). All ten questions (Q1–Q10) are calculated directly in the page from `data/college_town_home_sales.csv`, with Q7–Q10 recalculating dynamically as controls change. The site also includes an interactive **Explore the sales** section (with filters, a city map, a living-area range slider, a home feature filter, side-by-side city comparison, a sortable results table, shareable URL filters, and a light/dark mode toggle), **Insights** on data quality and working with a coding agent, and a **Data and methods** section.

## [Live site](https://tcald04.github.io/campustown-home-sales-site)

## Data notes
* **Price scope:** Valid prices are `sale_price` values from $10,000 to $5,000,000, inclusive (35,371 of 35,442 rows, excluding 40 sales below $10,000 and 31 above $5,000,000, up to $81,510,000). Q1, Q4–Q8, Q10, and Explore use valid prices. Q2 and Q3's first ranking use all rows; Q3's second ranking uses valid prices; and Q9 uses all rows with a `sale_date`. Blank prices are excluded wherever a price is required.
* **Days on market:** Calculated as `contract_date` minus `list_date` in days, using only rows that have both dates. Blank dates are excluded and never treated as zero.
* **Missing values and outliers:** Blank garage, basement, and fireplace features are treated as *Unknown*, not *No*. For Q6, rows are included only when `tax_annual_amount` is greater than $0 and less than 10% of `sale_price`, in addition to the valid-price rule. Duplicate street addresses are retained because `listing_id`, not street address, is the unique row key.
* **Definitions and summaries:** City means city and state together (18 values, e.g., `Champaign, IL`); campus area means the `university` column (11 values). Year and month come from `sale_date`. Medians are used unless a question asks for the mean.

## Tools used
* **Coding agents:** GitHub Copilot and/or ChatGPT-6 Luna Codex
* **Verification:** Tableau (used to cross-check early calculations)
* **Hosting:** GitHub Pages via GitHub Actions
## Citation
College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.
