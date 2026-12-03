# NSN College Scoreboard — enrollment data

First-year enrollment figures taken from each institution's own **Common Data Set**, section B2, with the counts, denominators and sources needed to check every number.

**40 US institutions · Fall 2023, 2024 and 2025 · 117 rows**

| | |
|---|---|
| **Data** | [`nsn_cds_b2_black_firstyear.csv`](nsn_cds_b2_black_firstyear.csv) · [`nsn_cds_b2_black_firstyear.json`](nsn_cds_b2_black_firstyear.json) |
| **Methodology** | [`METHODOLOGY.md`](METHODOLOGY.md) |
| **Browse** | [nsn-scoreboard.github.io/data](https://nsn-scoreboard.github.io/data/) |
| **Licence** | CC BY 4.0 — free to use with credit |

---

## What this is

The Common Data Set is a standard reporting form that most US universities publish each year. Section B2 reports the entering class by race and ethnicity. The figures are public, but they sit in several hundred separate PDFs, spreadsheets and web forms, in inconsistent formats, and some institutions remove prior years from their own sites.

This dataset pulls section B2 for a set of institutions, records the counts and denominators rather than only the percentages, and states where every figure came from and how it was checked.

## What is measured

The published share is the count in the row **Black or African American, non-Hispanic** divided by the **B2 total** for the degree-seeking first-time first-year column.

Three things make this different from the figures institutions usually publicise:

- **One race per student.** B2 follows the IPEDS exclusive convention. A student reporting more than one race is counted once, under *Two or more races*, not in each race selected.
- **The denominator is the whole entering class** — including nonresident students and those whose race is not recorded. It is not a share of students who reported race.
- **Press and class-profile figures are excluded.** They are usually multi-select, often use a reduced denominator, and are typically larger. Both kinds of number can be correct; they are not comparable.

Harvard, Fall 2025, is the clearest example in this dataset. The university's own release reports **11.5%** Black among students who self-identified their race, counted in every race selected. The same entering class on the CDS B2 basis is **5.80%** (97 of 1,673), with race unknown at 6.1%. Both figures are Harvard's.

## Race unknown is published alongside

Every row carries the share of the entering class whose race is not recorded, because reading the Black share without it is misleading. Those students sit inside the denominator.

In Fall 2025 that share runs from **1.0%** at the University of Georgia to **10.2%** at the University of Washington. Two institutions' Black shares are not strictly comparable unless their unknown shares are compared too.

## How figures are checked

Each figure passes five checks — metric-type match, scale honesty, source-to-claim match, labelling consistency, neutrality — and two more that were added after they caught real failures:

**Collision check.** Every new denominator is compared against every denominator already in the dataset. An exact four-digit match with an unrelated institution stops the figure until the source is re-stated. Added after a submission produced first-year totals matching another university's digit for digit.

**Most-surprising-cell-first.** The least plausible figure in a submission is verified before the others. A 19.5% single-year fall in the University of Arizona's first-year class was confirmed against the university's own census release before publication.

The `verification` column records the standard each row met. The highest is a direct download from the institution's own domain, read from the file bytes, with a SHA-256 hash recorded.

## Known limitations

Stated here rather than buried, because a reference source that hides its weak points is not one.

- **Brown University is held, not published.** No Common Data Set file exists on any Brown domain. The only copies are third-party mirrors, and the Fall 2025 mirror reports a C1 total identical to Brown's Fall 2024 total — the signature of a copy error.
- **University of Chicago, Fall 2023, is not on the stated basis.** That year's B2 total exceeds the university's own first-time first-year count by exactly the number of other-first-year students. It is published as the institution reports it, and flagged.
- **Fall 2025 is CDS-only.** IPEDS EF2025A has not been released, so no Fall 2025 figure here is IPEDS-confirmed.
- **Scope is inferred rather than stated** for Emory, the University of Florida and Florida State. Their files do not name the campuses covered; the scope is derived from IPEDS unit separation.
- **University of Arizona figures were read from page images**, because Arizona's PDFs carry no digits in the text layer.
- Five of 120 school-years come from third-party mirrors rather than the institution's own domain, and are flagged as such.

Full detail in [`METHODOLOGY.md`](METHODOLOGY.md), including every B2/C1 disagreement and all published corrections.

## Corrections

Corrections are published and kept, not quietly edited. Three so far:

- A card comparing Harvard and UNC was **restated** after it emerged that it used each institution's own release figures, on a basis not comparable to the CDS.
- A claim that Harvard's 11.5% covered only US citizens and permanent residents was **withdrawn** when the supporting page could not be retrieved.
- A scope note saying Texas A&M excluded Galveston was **corrected**. The CDS does not separate Galveston or McAllen, and the university's own release reports 12,531 first-time students including both against a B2 total of 12,530.

Found an error? Open an issue. Corrections will be published.

## Columns

| Column | Meaning |
|---|---|
| `institution` | Institution name |
| `scope` | Campuses or colleges covered, where the CDS reports a subset |
| `fall_year` | Fall entry year |
| `black_count` | Black or African American non-Hispanic, first-time first-year |
| `first_year_total` | B2 total, degree-seeking first-time first-year |
| `black_pct` | `black_count` ÷ `first_year_total` |
| `race_unknown_count` | Race and ethnicity unknown, same column |
| `race_unknown_pct` | `race_unknown_count` ÷ `first_year_total` |
| `counts_recorded` | Whether counts and denominators are on record for this row |
| `verification` | How the figure was checked |
| `source_url` | Institutional research office or document location |
| `notes` | Caveats specific to the row |

## Citation

> NSN College Scoreboard, *First-year enrollment from Common Data Set section B2*, 2026. https://github.com/nsn-scoreboard/data

Licensed CC BY 4.0. Free to use, including commercially, with credit.
