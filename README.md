# SQL Financial Statement Analysis of Indian Companies

A 10-year profit and loss comparison of four listed Indian companies (TCS, Infosys, Hindustan Unilever and Maruti Suzuki), built in MySQL.

## Objective
To compare how fast each company grew and whether its profit margin improved or shrank between FY2017 and FY2026, the way an equity research or credit analyst would.

## Data
Annual profit and loss statements from Screener.in, FY2017 to FY2026 (years ending March), in Rs crore. 15 line items per year (sales, costs, depreciation, interest, tax, net profit and others). 40 rows in one table called income_statement.

## Tools
- MySQL 8 and MySQL Workbench
- Excel (reshaping and cleaning the exports)

## What I did
- Downloaded each company's profit and loss from Screener.in
- Reshaped it in Excel so there is one row per company per year, with standard column names
- Imported all four companies into one MySQL table
- Wrote SQL for net profit margin, year-on-year growth (LAG window function) and 9-year CAGR (CASE and POWER)
- Checked unusual results against the underlying lines before reporting them

## Key findings
1. Sales growth per year, FY2017 to FY2026 (CAGR): Maruti 11.63%, Infosys 11.24%, TCS 9.50%, HUL 7.67%.
2. Net profit margin fell for three of the four companies: TCS 22.29% to 18.43%, Infosys 20.96% to 16.48%, Maruti 11.03% to 8.01%.
3. Maruti grew fastest but has the lowest and falling margin, so its growth did not translate into better profitability.
4. HUL's margin appears to jump from 17.36% in FY2025 to 23.33% in FY2026. This is driven by other income of 4,923 against 1,355 the year before, so it looks like a one-off. Its margin was steady at about 17% from FY2020 to FY2025.
5. TCS sales growth slowed from 17 to 19% in FY2019, FY2022 and FY2023 to about 4.6% in FY2026.

## Limitations
- Only four companies, so these are not conclusions about whole sectors.
- The sectors differ (IT, FMCG, auto), so margins are not directly comparable across them.
- Only the profit and loss is covered. There is no balance sheet yet, so no ROE or debt analysis.
- Net profit is as reported and includes one-offs, such as HUL in FY2026.
- Data is from Screener.in and has not been checked against annual reports.

## Files
- queries.sql: the SQL used
- Screenshots of the query results

## Next steps
- Add balance sheet data to calculate ROE and debt-to-equity
- Add more companies and sectors
- Build a Power BI dashboard on top of the table
