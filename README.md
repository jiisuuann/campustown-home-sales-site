# What homes sell for near campus

This website compares median home sale prices across 18 college towns in the United States. It uses the college-town home sales dataset to show how typical sale prices differ from one town to another.

| Path | What it is |
|---|---|
| `index.html` | The public website, including the median price chart, ranked table, and browser-side calculations |
| `data/college_town_home_sales.csv` | The source dataset, version 1.0: 35,442 home sales |
| `data/college_town_home_sales.xlsx`, `.sqlite`, `.duckdb`, `.parquet` | The same dataset in alternative formats for independent analysis and checks |
| `docs/data_description_sheet.md` | Column definitions and known data-quality limitations |
| `AGENTS.md` | Project instructions for the AI coding agent |
| `AGENT_LOG.md` | Record of AI coding-agent prompts and work |
| `scripts/` | Supporting scripts and their documentation |
| `.github/workflows/pages.yml` | GitHub Actions workflow that publishes the site to GitHub Pages |

The supplied dataset files are kept unchanged. The site uses the CSV file directly; SQLite and DuckDB also contain a `home_sales` table for separate checks.

## What this site is for

The site answers: **How do median home sale prices compare across college towns?** It is intended for anyone exploring differences in housing sale prices near university campuses.

- A horizontal bar chart ranks all 18 towns by median sale price.
- A table lists each town's rank, median sale price, and number of included sales.
- Prices are displayed in whole U.S. dollars.

## Live site

https://jiisuuann.github.io/campustown-home-sales-site/

## Data notes

The website loads `data/college_town_home_sales.csv` and calculates the chart and table values in the browser.

- **Included sales:** Rows with numeric `sale_price` values of at least **$1,000**. Values below this threshold are excluded because the dataset description flags implausibly low prices.
- **Grouping:** Sales are grouped by `city` and `state`.
- **Median sale price:** Sale prices are sorted within each town; for an even number of sales, the two middle prices are averaged.
- **Sale counts:** The table shows the number of included sale records per town. Repeated street addresses are not removed, since they can represent different units or transactions.
- **Ranking and display:** Towns are ordered by median sale price, highest first. Displayed prices are rounded to the nearest whole dollar.

The analysis does not use `home_type`, calculate days on market, or remove high-priced outliers. Source values are not independently verified against county records. See `docs/data_description_sheet.md` for the dataset's five documented data-quality cautions.

## Tools we used

- **OpenAI Codex:** AI coding agent used to implement and refine the webpage.
- **HTML, CSS, JavaScript, and SVG:** Responsive webpage, data parsing, median calculations, bar chart, and table; no external application framework.
- **GitHub:** Public source repository, version history, and pull requests.
- **GitHub Actions and GitHub Pages:** Automated publication of the website.

Agent work and checks are recorded in `AGENT_LOG.md`.

## Citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.

