# Changelog

## 1.2.0 (2026-11-30)
- Rolling expansion: after the planned contracts, the model enters the next-ranked countries at a set rate (default 2.5 a year, 15 countries by year 10 in the first-wave scenario), so revenue keeps growing after each country saturates. "Uganda only" switches it off.
- Revenue view can show 5 or 10 years; the 5-year view keeps year 10 as a reference bar.
- Added a cumulative operating result line, a cumulative column in the yearly table, and a cumulative figure on the key results.
- Countries added by rolling expansion are marked in the country table.
- Two new tests (expansion order; revenue keeps rising after the first wave).

## 1.1.0 (2026-11-20)
- Split the investor page script into a pure calculation core (`core.js`), inputs (`params.js`), data and page code (`app.js`).
- Monte Carlo is seeded and reproducible; results are flagged when inputs change after a run.
- Fixed percentile rank exceeding 1 for the top country in a measure.
- Added unit tests, ESLint and a GitHub Actions workflow.

## 1.0.0 (2026-11-20)
- Investor memo rebuilt around national government contracts: setup fee per dispatch centre, annual fee per person covered, fee per verified dispatch.
- Ten-year model runs contract by contract; Monte Carlo now samples contract signing delays, lost contracts and correlated market conditions.
- Country ranking across 72 low and lower-middle income countries from World Bank and WHO data.
- Costs extended with community responder network, technical staff per centre and overhead.

## 0.1.0 (2026-11-19)
- First interactive investor page and homepage design demo.
