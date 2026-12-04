# Project Status & Reproducibility

## Source assets present

The repository contains:
- Content_Data_original.csv — original catalogue metadata
- Content_Data.xlsx — Excel workbook
- Visualization.pbix — Power BI report
- Business_Problem.docx — business problem document
- Supporting methodology, KPI and findings documentation

The Power BI filename is Visualization.pbix.

## Independent source-data checks completed

The original CSV was independently profiled:
- 8,807 rows and 8,807 unique show_id values
- 6,131 Movies and 2,676 TV Shows
- 10 blank date_added values
- 4 blank ratings
- 831 blank country values
- 10,012 title-country assignments and 19,323 title-genre assignments after splitting multi-valued fields

These figures describe the source CSV. They do not prove that the workbook or PBIX uses the same transformations or displays the same measures.

## Still to validate in Excel and Power BI

| Asset / check | Required validation |
|---|---|
| Excel workbook | Inspect source steps, formulas, data types and row counts |
| Power Query | Confirm date parsing, null handling, country/genre splitting and duplicate treatment |
| Data model | Inspect relationships, cardinality, filter direction and bridge-table behaviour |
| DAX measures | Compare distinct-title measures with independent source calculations |
| Dashboard | Check KPI cards, slicers, cross-filtering and totals |
| Dataset attribution | Confirm original source and applicable redistribution terms |

## Important modelling note

Country and genre are multi-valued attributes. A title may contribute to more than one country or genre assignment. Group-level counts can therefore sum to more than the total number of titles. Use distinct title counts for category measures and document the intended denominator.

## Evidence boundary

Source-data profiling is complete for the CSV. Internal Excel and PBIX calculations have not been inspected, so those deliverables should not yet be described as fully validated.
