Every book on the shelf gets a release date, even when no source has one. Where the date comes from decides which badge, if any, you see.

## Where each date comes from

The app tries these in order and uses the first one it finds:

| Order | Source | Badge |
|---|---|---|
| 1 | GCD's on-sale date | none |
| 2 | Marvel Database release date, when the issue matches exactly (same series, number and cover month) | none (the source is shown on the issue page) |
| 3 | A GCD date that GCD itself marks as uncertain | **uncertain** |
| 4 | A Marvel Database date from a looser match (cover year off by one, annuals named like "Silver Surfer '97", or a collected edition) | **uncertain** |
| 5 | An estimate from the same series: how far before the cover date its other issues usually came out that year | **estimated** |
| 6 | An estimate from the cover date: about 45 days before the cover month | **estimated** |

Estimates are moved to the new-comic day of that era (see below).

**No book is ever left out because it has no date.** It appears in its best-guess week with a badge.

If GCD's date is more than six months away from the cover month and the Marvel Database has a sensible date, the app uses the wiki's date. That's almost always a typo in GCD.

## How accurate is each source?

We compared each method with GCD's dates on 3,568 Marvel issues from 1999–2006 where both had one:

| Method | Same day | Same week | Within a week | Off by over a month |
|---|---|---|---|---|
| Marvel Database | 89.7% | 92.6% | 95.5% | 1.7% |
| Estimate from the same series | 43.7% | 45.6% | 76.3% | 3.7% |
| Estimate from the cover date | 20.9% | 21.0% | 60.4% | 6.1% |

Across all years, the Marvel Database agrees with GCD on the same week 91.5% of the time. It's less reliable for collected editions and for the 1980s, where the two sources seem to record different dates (probably newsstand versus comic-shop dates). For those, GCD's date wins.

## Weeks and new-comic day

A week on the shelf runs **Monday to Sunday**, and each book shows on its real release day. The day new comics arrived changed over the years:

| Years | DC | Marvel |
|---|---|---|
| Before the mid-1950s | no regular day (shown by month) | no regular day |
| Mid-1950s–1976 | Tuesday or Thursday | Tuesday (from 1961) |
| 1977–1987 | Tuesday | Tuesday |
| 1988–1995 | Thursday | Tuesday |
| 1996–2019 | Wednesday | Wednesday |
| 2020 | Tuesday or Wednesday | Wednesday |
| 2021–2023 | Tuesday | Wednesday |
| 2024 on | mostly Wednesday | Wednesday |

Holiday weeks often shipped a day late.
