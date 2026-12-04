# Superstore | Power BI Sales & Profitability

An editable Power BI Project (.pbip) authored in PBIR with an import-mode semantic model, 12 DAX measures and 39 native visuals across three report pages. It is not a compiled .pbix or published Power BI Service dashboard.

## Open the project
1. Extract the entire ZIP into a short local folder, e.g. C:\BI\Superstore. Keep both folders beside Superstore.pbip.
2. Open Superstore.pbip in the latest standard Windows Power BI Desktop. If needed enable Power BI project and enhanced report format preview features in Options > Preview features and restart.
3. Select Home > Refresh. When prompted for the GitHub source, select Anonymous and Public privacy level. The project imports the public CSV at https://raw.githubusercontent.com/taqiadnan-alt/superstore-retail-analysis/main/Sample_-_Superstore.csv (source repository reports 9,994 rows; raw file not downloaded or independently tested here).
4. If the web import fails, download the classic Sample Superstore CSV from https://github.com/taqiadnan-alt/superstore-retail-analysis/blob/main/Sample_-_Superstore.csv (Download raw file), or https://www.kaggle.com/datasets/vivek468/superstore-dataset-final. Open Transform Data > Superstore > Advanced Editor and replace Web.Contents("...") in the Source step with File.Contents("C:\path\Sample - Superstore.csv"). Adjust date locale if your CSV version differs.
5. After refresh, check 9,994 lines, 5,009 distinct orders, $2.297M revenue, $286.4K profit, 12.47% margin and 15.62% average discount. File > Save As > Power BI Desktop file (.pbix) if required.

## Pages
- Executive Overview: revenue, profit, margin, orders, discount, monthly trend, region and category comparison.
- Discount & Profitability: discount bands, high-discount net profit, loss rate, category and subcategory review.
- Regional & Customer Analysis: regional margin, segment revenue, state profitability and customer results.

## Business recommendations
1. Test approval thresholds for discounts above 20%; these lines collectively lost about $135K in published benchmark analyses.
2. Review furniture sourcing, pricing and promotions (historical margin ~2.49%).
3. Prioritize high-margin technology products (~17.4% category margin).
4. Audit pricing and category mix in Central region (~7.92% margin versus West ~14.94%).
5. Use demand planning to sustain 2017 sales growth (~20.4% YoY), tracking margin as well as revenue.

Historical associations do not establish causation. These are published reference benchmarks and hypotheses, not independently verified findings or implemented outcomes.

## Validation status
The project JSON and internal field references were checked programmatically. Windows Power BI Desktop is unavailable here; actual opening, refresh, rendering and export to PBIX have NOT been tested. The preview PNG is a separately generated layout illustration using published benchmarks, not a screenshot of Power BI. No source data is cached or bundled. If a newer Desktop version changes its project schema or rejects the base theme, the definitions may need adjustment. Verify all visuals and totals before uploading to GitHub.

## Sources
- https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview
- https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-report
- https://github.com/taqiadnan-alt/superstore-retail-analysis
- https://github.com/mohamednsafi/superstore-sales-analysis
- https://github.com/anurinadutta/superstore-profit-analysis

## Fix: measure name collision
Renamed the Profit measure to Total Profit while retaining the Profit source column. Updated dependent DAX and report field bindings. All column/measure name collisions and report field bindings checked statically. Desktop opening and data refresh still require local validation.

