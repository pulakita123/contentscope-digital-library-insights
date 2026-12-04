# Key Findings & Interpretation

The findings below were independently recalculated from Content_Data_original.csv. They are source-data results, not confirmation that the PBIX visuals or measures display the same values.

## 1. Catalogue composition

| Content type | Titles | Share |
|---|---:|---:|
| Movie | 6,131 | 69.6% |
| TV Show | 2,676 | 30.4% |
| **Total** | **8,807** | **100%** |

The source contains 8,807 rows and 8,807 unique show_id values. No duplicate title IDs were found.

## 2. Additions by year

The date_added field is blank for 10 titles. Among records with a year present, the highest addition count is **2,016 in 2019**, followed by 1,879 in 2020, 1,649 in 2018 and 1,498 in 2021.

The series format grew faster in relative terms than movies between 2015 and 2021:
- TV Show additions increased from 26 to 505 (approximately 19.4 times).
- Movie additions increased from 56 to 993 (approximately 17.7 times).

This selected-period comparison supports faster relative growth for TV Shows, but movies remain the larger format in the overall catalogue. Additions did not rise continuously every year.

## 3. Country and genre assignments

Country and genre are multi-valued text fields. Splitting them into individual labels produces:
- **10,012 title-country assignments** across titles with a populated country field.
- **19,323 title-genre assignments**.

The most frequent country assignment is **United States (3,690)**, followed by India (1,046) and the United Kingdom (806). The most frequent genre assignments are **International Movies (2,752)**, **Dramas (2,427)** and **Comedies (1,674)**.

These are assignment counts, not unique-title counts across all categories. A title associated with multiple countries or genres contributes to multiple groups. Country is blank for 831 titles.

## 4. Data-quality observations

- 10 titles have no date_added value.
- 4 titles have no rating value.
- 831 titles have no country value.
- No blank title IDs, blank titles, blank content types or duplicate title IDs were found in the source CSV.

## Business interpretation and limitations

The catalogue is movie-heavy overall, while TV Show additions expanded slightly faster over the selected 2015–2021 interval. The country and genre distributions describe catalogue representation, not viewer preference, audience demand or content profitability. Those questions require viewership, engagement and cost data.

## Validation still required

The Excel workbook and PBIX internals have not been inspected. Before claiming the dashboard is validated, compare its title counts, year trends, country/genre measures and slicer behaviour with these independently calculated results. In particular, confirm that country and genre visuals use distinct-title logic appropriate for multi-valued fields.
