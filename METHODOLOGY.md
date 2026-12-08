# Methodology

NSN College Scoreboard publishes first-year enrollment figures taken from each institution's own Common Data Set. This document states exactly what is measured, what is excluded and why, how each figure is checked, and where the record is thin. It is written so that any reader can reproduce or falsify any number in the dataset.

## 1. What is measured

**Common Data Set, section B2, "Degree-Seeking First-Time First Year" column.**

The figure published is the count in the row *Black or African American, non-Hispanic*, divided by the B2 TOTAL for the same column.

Three properties of this measure matter:

**One race per student.** B2 follows the IPEDS exclusive convention: a student who reports more than one race is counted once, in *Two or more races*, not in each race they selected. A student is in exactly one of the nine categories.

**The denominator is the full entering class.** It includes nonresident students and students whose race is not known. It is not a count of students who reported race, and it is not a count of US citizens and permanent residents.

**One year, one cohort.** Each row is a single fall entering class of first-time, first-year degree-seeking students. Transfers are not included.

## 2. What is excluded, and why

**Press releases and admissions "class profile" figures are not used.**

Institutions commonly publish a class profile alongside or instead of the CDS. These figures are usually produced on a different basis and are typically larger. Two differences recur:

- *Multi-select counting.* A student selecting more than one race appears in the percentage for each race they selected. Categories can then sum to well over 100%.
- *A reduced denominator.* The share is often taken over students who chose to report race, or over US citizens and permanent residents, rather than over the entering class.

Neither practice is wrong. They answer a different question, and mixing them with B2 produces a comparison that is not a comparison.

A worked example from this dataset. For Fall 2025, Harvard's own release reports 11.5% Black among students who self-identified their race, with students counted in every race they selected. The same entering class on the CDS B2 basis is 5.80% (97 of 1,673), with race unknown at 6.1%. Both numbers are Harvard's. They are not interchangeable.

**Figures that could not be sourced are left blank, never estimated.** The University of Virginia did not publish a Fall 2025 count; that cell is empty. No figure in this dataset is back-calculated from a published percentage.

## 3. Section B2 rather than B1 or C1

Where an institution's B1, B2 and C1 totals disagree, B2 is used throughout and the discrepancy is recorded in the row's notes.

Known disagreements in this dataset:

| Institution | Year | B2 | C1 | Resolution |
|---|---|---|---|---|
| New York University | 2024 | 5,641 | 5,666 | Share is 4.20% either way |
| University of Pennsylvania | 2023-25 | — | B2 +1 / +2 / +6 | B2 used |
| Georgia Institute of Technology | 2024 | 3,846 | 3,850 | B2 used |
| Georgia Institute of Technology | 2025 | 4,059 | 4,071 | B2 used |
| University of Georgia | 2023 | 6,146 | 6,150 | B2 used |
| Johns Hopkins University | 2025 | 1,389 | 1,378 | B1 and H1 also give 1,389; B2 used. Share is 4.0% on B2, 4.1% on C1 |
| University of Arizona | 2024 | 9,287 | 9,240 | B2 used |
| University of Arizona | 2025 | 7,477 | 7,492 | B2 used |

## 4. Scope

Where an institution's CDS covers a subset of its campuses or colleges, the subset is named in the `scope` column and is carried on every published card. Regional campuses are excluded throughout because the CDS excludes them.

Scopes in this dataset include: Arizona State (Campus Immersion only; Digital Immersion files a separate CDS), Boston College (excludes Messina and Woods Colleges), Columbia (Columbia College and Columbia Engineering; General Studies files separately), Emory (Atlanta campus), Georgetown (main campus; Qatar excluded), Johns Hopkins (Krieger, Whiting and Peabody), NYU (New York campus; Abu Dhabi and Shanghai excluded), Ohio State (Columbus), Penn State (University Park), Texas A&M College Station (Galveston and McAllen appear to be included), UNC Chapel Hill (transfers excluded), University of Florida (UF Online excluded), University of Washington (Seattle).

## 5. Race unknown

The share of an entering class whose race is not reported is published alongside the Black share wherever it is recorded, because the two move together and reading one without the other is misleading.

A Black share that falls while the unknown share rises has not necessarily fallen. Those students are inside the denominator. The unknown share varies widely across institutions in the same year — in Fall 2025 it ranges from under 0.5% to above 10% — so cross-institutional comparisons of the Black share are not comparisons of like with like unless the unknown shares are also compared.

A separate caution: an institution's own release may report a *did not disclose* share that differs from the CDS race-unknown share, because the two are computed on different denominators. Where both exist, the CDS figure is labelled as such.

## 6. Verification

Every figure passes five checks before publication. Any single failure stops it.

1. **Metric-type match.** Both sides of any comparison are on the same basis. A CDS B2 figure is never set against a press figure.
2. **Scale honesty.** Shared scale, zero baseline, no independent per-panel scaling.
3. **Source-to-claim match.** The figure traces to the institution's own document, with caveats carried on the published artifact rather than held back.
4. **Labelling consistency.** Scope, denominator and unknown share are stated.
5. **Neutrality.** No directional language, no causal claim, no ranking by merit.

Two further checks were added after they caught real failures.

**Collision check.** Every new denominator is compared against every denominator already in the dataset. An exact match with an unrelated institution stops the figure until the source is re-stated. This was added after a submitted pair produced two first-year totals that matched a different university's totals digit for digit. In that instance the match proved to be coincidence — confirmed by a C1 cross-check and by completely different row-level data — but internal arithmetic consistency alone could not have distinguished coincidence from contamination, which is the point.

**Most-surprising-cell-first.** The least plausible figure in any submission is verified before the others. A 19.5% single-year collapse in the University of Arizona's first-year class was checked against the university's own census release and its institutional research office before publication, and confirmed.

### Verification levels

The `verification` column records how each figure was checked. They are not equivalent and the dataset does not pretend they are.

- **Hash-verified** — the source document was downloaded from the institution's own domain and read from the file bytes, with a SHA-256 hash recorded. This is the standard. Johns Hopkins, Arizona and Arizona State meet it.
- **Row-sums and cross-checks** — the nine category counts sum exactly to the published total, and the figure agrees with B1, C1 or IPEDS where those are available.
- **Cell-verified** — a specific cell was read directly from the source document, with page and row recorded.
- **Counts not recorded** — one institution in this dataset, Brown, carries a percentage with no count or denominator. Brown publishes no Common Data Set file on any Brown domain; the only copies are third-party mirrors, and the Fall 2025 mirror reports a figure identical to Brown's Fall 2024 total, which is the signature of a copy error. Those mirror counts are deliberately not published here. The row is marked `counts_recorded = no`. Thirteen other institutions carried percentages only until the December 2026 re-pull, which recovered their counts from the institutions' own files.

## 7. Known limitations

Stated plainly, because a reference source that hides its weak points is not one.

- **Brown University is held, not published.** No Common Data Set file exists on any Brown domain; the institutional research site publishes only a current-year dashboard with no undergraduate race view. The only copies are third-party mirrors, and the Fall 2025 mirror reports a C1 total identical to Brown's Fall 2024 total, which is the signature of a copy error. Brown's counts are therefore withheld rather than published at a lower standard.
- **Scope is inferred rather than stated for three institutions.** Emory's files never name a campus; the Atlanta scope is derived from an exact IPEDS match. The University of Florida's pages are headed Main Campus and UF Online is a separate IPEDS unit, but no exclusion is stated. Florida State's Panama City inclusion is inferred from IPEDS practice. Carnegie Mellon, by contrast, states its Pittsburgh scope explicitly.
- **Five of 120 school-years come from third-party mirrors rather than the institution's own domain**: Texas A&M for Fall 2023 and 2024, where the university serves only the current year. These are flagged in the data rather than silently substituted.
- **Source form varies.** MIT and Florida State publish the Common Data Set as web pages rather than files, so hashes are of saved responses. Texas publishes through a Box tenant, Chicago through a content delivery network, Vanderbilt as spreadsheets. All are institutional; none is a plain document on a university path.
- **Fall 2025 is CDS-only.** IPEDS EF2025A has not been released, so no Fall 2025 figure in this dataset is IPEDS-confirmed. Fall 2023 and Fall 2024 figures are, where noted.
- **Columbia's first-year total rises 21.2%** between Fall 2024 (1,483) and Fall 2025 (1,797). The 2025 figure is confirmed by row sums. The earlier denominators have not been independently re-checked and this may be a basis or scope change rather than a real increase.
- **University of Chicago's Fall 2023 figure is not on the stated basis.** That year's B2 total of 1,749 exceeds the university's own first-time first-year count of 1,625 by exactly 124, which equals the other-first-year rows in section B1. The column includes students who are not first-time. No corrected figure can be computed, because the Black count is not broken out, so the figure is published as the institution reports it and flagged here. The 2024 and 2025 columns are internally consistent.
- **University of Arizona figures were read from page images.** Arizona's CDS PDFs carry no digits in the text layer. Values were read from rendered pages and tie out by row sums and by B1 equalling B2 in all three years, but they were not extracted from machine-readable text.
- **Stanford's Fall 2025 B2** includes students who deferred enrollment from a prior year and, from 2025-26, early-start athletes; C1 excludes them (1,839 against 1,866). The basis differs from earlier years and the added students are not broken out by race in any published source, so the direction of the effect on the Black share is unknown.
- **Brown's Fall 2025 figure** came from an archived copy rather than Brown's live site.
- **Several institutions publish only the current year's CDS**, removing prior years. Where a figure comes from an archived copy, the row says so.

## 8. Corrections

Published corrections, retained permanently.

**Card #1, Harvard and UNC Chapel Hill, restated.** The original card used each institution's own release figures — Harvard's multi-select, reported-race-only basis, and UNC's first-year-plus-transfer basis — and labelled them "% of class." Those figures are accurate as statements about what each institution published. They are not comparable to the CDS B2 basis used on every subsequent card. A restated card was published on the B2 basis for both institutions. The original was left standing rather than deleted.

**Harvard denominator claim, withdrawn.** A published post stated that Harvard's 11.5% figure for the Class of 2029 covered US citizens and permanent residents who reported race. The supporting evidence was a cached copy of a page that has since been replaced, and the claim could not be reproduced from any retrievable source. It was withdrawn. The multi-select point is independently documented and stands.

**Texas A&M scope, corrected.** NSN previously stated that Galveston was excluded from Texas A&M's figures. That was wrong. The Common Data Set does not separate Galveston or McAllen, and the university's own release reports 12,531 first-time students including both campuses against a Fall 2024 B2 total of 12,530. The published percentages are unaffected, since only the scope label was incorrect.

**Virginia Tech, rejected before publication.** A submitted pair was held after two of its three first-year totals matched a different university's totals exactly. Re-examination showed the match was coincidence. The pair remains unpublished on a separate ground: two of its three years were available only from archived copies, the institution having removed them from its own site.

## 9. Sources

Every figure comes from the institution's own Common Data Set, published by its institutional research office. The `source_url` column gives the office or document location where recorded. Where that column is empty, the figure predates the practice of recording source URLs in the working record and is part of the same gap as the missing counts.

This dataset is free to use with attribution to NSN College Scoreboard. Corrections are welcome and will be published.
