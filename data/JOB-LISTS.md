# Job list files

Rebuilt once a day from the same rows as the tables in this repository. Last build: 2026-12-25.

| File | What is in it | Rows |
|---|---|---|
| [internships.csv](internships.csv) | Every internship on the list, newest first | 3,086 |
| [new-grad-no-years.csv](new-grad-no-years.csv) | New grad and entry-level roles whose posting asks for 0 years of experience or gives no number, newest first | 931 |
| [../application-tracker.csv](../application-tracker.csv) | Blank application tracker for Google Sheets or Excel | template |

## Columns

- `company`, `role`, `location`: as the employer wrote them. Several cities are separated by a semicolon.
- `field`: assigned from the job title by a program. It can be wrong.
- `years_asked`: what the posting says about years of experience. Blank for internships. “No years listed” does not mean no experience is needed.
- `posted`: the employer’s date (YYYY-MM-DD), or the day we first saw the role when the employer gives none.
- `sponsorship_record`: the same text as the Sponsorship record column in the tables. Past H-1B filings are history, not a promise.
- `apply_url`: the employer’s own posting.
- `gofferx_url`: the same role on GofferX. Blank when there is no page for it.
- `checked`: the day this file was built. A role stays only while it is still on the employer’s site.

Text that starts with `=`, `+`, `-` or `@` has a leading apostrophe so that spreadsheet programs show it as text.

## License

The compilation is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit “GofferX (gofferx.com)” and link to https://github.com/BigFiiish/Summer2027-Internships-H1B. Job postings belong to the employers that published them.

Filter the same roles by field and city on [GofferX](https://gofferx.com/jobs/new-grad?ref=github-csv).
