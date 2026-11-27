# H-1B LCA Filings by Employer, FY2026 Q3 (U.S. DOL)

Every employer in the U.S. Department of Labor's FY2026 Q3 H-1B labor condition application (LCA) disclosure file, with filing counts by case status, plus each employer's largest worksite state and occupation groups with offered wages. Compiled by [GofferX](https://gofferx.com) from the public DOL file. The same data powers the report [H-1B sponsors in FY2026](https://gofferx.com/reports/h1b-sponsors-fy2026).

- **Source:** U.S. DOL OFLC, LCA disclosure data, FY2026 Q3 — https://www.dol.gov/media/LCA_Disclosure_Data_FY2026_Q3.xlsx (downloaded 2026-11-05; DOL performance data page: https://www.dol.gov/agencies/eta/foreign-labor/performance)
- **Coverage:** fiscal year 2026 through Q3 (2025-10-01 to 2026-06-30); DOL's quarterly files are cumulative within the federal fiscal year, which starts October 1
- **Size:** 53,721 employers, 426,952 H-1B filings, 101,872 employer × state × occupation groups (7,173 with wages)
- **License:** Creative Commons Attribution 4.0 International (CC-BY-4.0) for this compilation; the underlying DOL records are U.S. government works
- **Updated:** 2026-11-05

## Files

| File | Rows | Size | SHA-256 |
|---|---|---|---|
| `employers.csv` | 53,721 | 7.2 MB | `f07cb79a517425bb5703dd6380167d4781bb4d7e4c3afd8ccda4d336ce5bbfa4` |
| `employer-groups.csv` | 101,872 | 8.7 MB | `617b47c5df827b2aca5f634d6f9621c8f6bbcd0c028a2fbe1d911f6e0d577e74` |

Also downloadable from https://gofferx.com/reports/h1b-sponsors-fy2026/employers.csv and https://gofferx.com/reports/h1b-sponsors-fy2026/employer-groups.csv. UTF-8 with CRLF line endings; cells beginning with `=`, `+`, `-` or `@` are prefixed with `'` so spreadsheets do not run them as formulas.

## employers.csv

One row per employer, sorted by filings (most first).

| Column | Type | Description |
|---|---|---|
| `employer_name` | string | Employer name as written on the filings (names differing only in punctuation or letter case are combined; different legal entities are separate rows). |
| `filings` | integer | H-1B labor condition applications (LCAs) in the file, all case statuses. |
| `certified` | integer | Applications with case status Certified. |
| `withdrawn` | integer | Applications withdrawn (including Certified - Withdrawn). |
| `denied` | integer | Applications denied. |
| `certified_share` | number | certified / filings, 4 decimals. |
| `wage_data_filings` | integer | Filings covered by this employer's wage groups (certified, full-time, annual wage $1,000–$10,000,000, eight largest occupation × state groups). 0 if none. |
| `top_worksite_state` | string | Worksite state (two-letter code) with the most filings among the wage groups. Empty if no wage groups. |
| `top_occupation_group` | string | GofferX occupation group with the most filings among the wage groups (keyword grouping of SOC titles, not official SOC major groups). |
| `top_soc_title` | string | SOC occupation title with the most filings among the wage groups. |
| `gofferx_url` | string | GofferX page for this employer's filings, when the name maps back to exactly this legal employer. Empty otherwise. |

## employer-groups.csv

One row per employer, worksite state and SOC occupation title, for certified full-time filings that state an annual wage. Each employer keeps at most eight groups (its largest).

| Column | Type | Description |
|---|---|---|
| `employer_name` | string | Same as employers.csv. |
| `worksite_state` | string | Worksite state, two-letter code. |
| `soc_title` | string | SOC occupation title as DOL reports it. |
| `occupation_group` | string | GofferX occupation group (keyword grouping of SOC titles). |
| `filings` | integer | Certified full-time filings with an annual wage in this group. |
| `wage_p10` | integer | 10th percentile of the offered annual wage (lower end of the range on the filing). Empty when filings < 5. |
| `wage_median` | integer | Median offered annual wage. Empty when filings < 5. |
| `wage_p90` | integer | 90th percentile offered annual wage. Empty when filings < 5. |

## How it was built

1. Keep rows of the DOL file whose visa class is H-1B. Each row is one labor condition application.
2. Group employers by the employer name after lowercasing and removing punctuation and extra spaces. Different legal entities, parent companies and brands are not merged.
3. Count case statuses as DOL publishes them. `withdrawn` includes "Certified - Withdrawn".
4. For wages, keep certified, full-time filings with an annual wage between $1,000 and $10,000,000, using the lower end of the offered wage range. Group by worksite state and SOC title, keep each employer's eight largest groups, and record the 10th, 50th and 90th percentile. Wages are blank for groups with fewer than 5 filings.
5. Occupation groups use keyword rules on the SOC title, checked in this order: titles containing “Except Computer” → Engineering and architecture; Education; Computer, data and math; Engineering and architecture; Healthcare; Business and finance; Science and research; anything else is Other. This is GofferX's grouping, not the official SOC major groups.

## Limitations

- An LCA is an early step. It is not a visa approval, a lottery selection or proof that anyone was hired; USCIS decides petitions separately.
- Counts are applications, not people. One application can cover more than one position, and one person can appear on more than one application.
- The wage groups cover 101,872 groups and only each employer's eight largest, so state, occupation and wage columns describe part of the filings, not all of them.
- Offered wages are base wages on the filing, not total pay, and are not a salary estimate for any person.
- Employer names are as filed. The same company can appear under several legal names.

This dataset describes public filing data. It is not legal or immigration advice.

## How to cite

> GofferX (2026). H-1B LCA Filings by Employer, FY2026 Q3 (U.S. DOL). Data: U.S. Department of Labor, OFLC LCA disclosure data, FY2026 Q3. https://gofferx.com/reports/h1b-sponsors-fy2026

Questions or corrections: https://gofferx.com/contact
