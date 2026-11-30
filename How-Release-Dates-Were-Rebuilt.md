# A third of Marvel's 1999–2006 comics had no release date. Here's how I filled them in.

Pull List does one thing: you pick a week, and it shows you what came out. For most years that works. But the first time I scrolled to early 1999, the Marvel side of the shelf looked half empty. A typical week showed about five Marvel books. It should have been fifteen or twenty.

This page is the story of how I fixed that: the sources I used, the APIs that didn't help, how I checked the results, and the rules that came out of it. The short version of the rules lives on [[My Shelf]] and [[Release Dates]]. If you want to check my numbers against your own import, see [[Reproducing the Results]].

## Cover dates lie (on purpose)

If you're coming from the developer side, one bit of comics history matters here. The date printed on a comic's cover isn't when it went on sale. Publishers dated issues a couple of months ahead so they'd look fresh on the newsstand for longer. A comic with "March 1999" on the cover was usually in shops in early January.

So for a "what came out this week" app, the date I need is the **on-sale date**: the day the issue actually reached shops. That's the one that was missing.

## Where the data starts: the Grand Comics Database

The [Grand Comics Database](https://www.comics.org) (GCD) is a volunteer-built catalog of almost every comic ever published. It offers a full download of its database, which is where everything here starts. I used the SQLite version dated November 29, 2026. It's about 7.4 GB unzipped and holds around 2.6 million issues.

GCD is excellent. For DC books, about 99% of issues from 1990 on have an on-sale date, and creator credits are linked to creator records for almost everything. Marvel was a different story:

| Cover year | Marvel issues with an on-sale date in GCD |
|---|---|
| 1999 | 55% |
| 2001 | 62% |
| 2003 | 65% |
| 2006 | 69% |
| 2011 | 95% |

Flagship series were among the worst. *Uncanny X-Men* alone had over a hundred undated issues.

Here's the whole pipeline I ended up with, before I get into how I got there:

```mermaid
flowchart LR
    GCD[(GCD dump<br/>you download)] --> Shelf
    MDB[(Marvel Database dump<br/>optional, you download)] --> Dates
    Shelf[Labels and my shelf profile:<br/>show story comics] --> Dates[Date chain:<br/>pick the best date]
    Dates --> App[Weekly shelf<br/>in the app]
    CV([Comic Vine / Metron APIs<br/>your own keys]) -.covers only.-> App
```

## Step 1: maybe GCD already knows

Before looking anywhere else, I checked whether GCD had dates hiding somewhere I hadn't looked: on variant editions, in free-text notes, in distributor order codes, or flagged as "uncertain."

It mostly didn't. GCD does store guessed dates with an uncertainty flag (the site shows *Uncanny X-Men* #366 as "1999-01-06 ?"), but those were already counted. Out of 2,418 undated Marvel issues from 1999–2006, only 29 had a usable date on a variant edition. Nothing else came close.

## Step 2: the Marvel Database wiki

The [Marvel Database](https://marvel.fandom.com) is a fan wiki on Fandom with a page for nearly every Marvel issue. Most issue pages have both a cover date and a separate **release date** field. *Uncanny X-Men* #366's page says it came out on January 6, 1999.

Fandom's terms don't allow scraping, but every Fandom wiki offers an official download of its pages. I grabbed the "current pages" file (dated November 27, 2026, about 230 MB compressed), pulled the release date out of each of the 72,155 issue pages, and matched them against GCD.

Matching was the fiddly part. The same book can be "The Amazing Spider-Man" in one place and "Amazing Spider-Man Vol 2" in another, and some issues carry two numbers, like *Iron Man* "41 (386)". So I normalized names (lowercase, no leading "The", no bracketed notes), compared issue numbers, and required the cover month to match too. A match only counted if there was exactly one candidate.

That single source filled 1,575 of the 2,418 gaps.

![Marvel issues with a release date by cover year, before and after adding the Marvel Database: 1999 goes from 55% to 93%, 2006 from 69% to 86%](images/marvel-1999-2006-before-after.svg)

## Step 3: can I trust the wiki?

A source that fills gaps is only useful if it's right. The easiest test was to look at issues where *both* GCD and the wiki have a date, and see how often they agree.

On 3,568 Marvel issues from 1999–2006, the wiki matched GCD to the exact day 89.7% of the time, and landed in the same week 92.6% of the time. For comparison, I also tested two ways of estimating a date with no source at all: taking the cover month minus about 45 days, and using the typical gap for other issues in the same series that year.

![How often each method lands in the right week: Marvel Database 92.6%, estimate from same series 45.6%, estimate from cover date 21.0%](images/date-method-accuracy.svg)

The cover-date estimate looks reasonable on paper, but it only lands in the right week about one time in five. The wiki is four times better.

Two honest caveats. First, GCD and the wiki may share some sources, so agreement shows they're consistent, not that both are right. Second, the disagreements cluster: in runs of books that shipped late, like *Ultimate X-Men* #29–37 in 2003, the wiki is consistently one to eight weeks later than GCD, and I can't tell which is correct. As a sanity check, the matched dates fall on the right days of the week: 1,423 on a Wednesday (new-comic day at the time) and 77 on a Thursday (holiday weeks), with only 13 anywhere else.

## Steps 4 and 5: two APIs that didn't help

The obvious next move was the two big comic APIs. Both are free with your own key, and both have a "store date" field.

**[Metron](https://metron.cloud)** is an open, community-run database (CC BY-SA 4.0). Its API is pleasant to use, and it stores GCD issue IDs, so matching is exact with no name guessing. The limits are 20 requests a minute and 5,000 a day per user, so I throttled to 18 a minute and cached every response. I sampled 90 random issues from the remaining gaps. It found none of them. Even *Uncanny X-Men* #366 is in Metron with no store date. For this era, Metron has cover dates, not release dates.

**[Comic Vine](https://comicvine.gamespot.com/api/)** has the biggest catalog. Its API allows 200 requests per resource per hour, it's non-commercial only, and it blocks generic user agents, so I sent an honest one and kept requests at least three seconds apart. Out of 70 undated issues, none came back with a usable store date. It also taught me a matching lesson: searching for GCD's *Exiles* trade paperback "vol. 5" (2003) happily returned *Exiles* #5 (2001), a completely different book. I added a check that rejects any match unless the name is exact and the cover dates are close.

Neither API is useless. They're how the app will get cover images, using each person's own key. They just aren't date sources for books this old.

## Step 6: zooming out

Once the wiki worked for 1999–2006, I measured every decade. It helps in most of them, and across all years it agrees with GCD on the same week 91.5% of the time.

The exception is the 1980s. For 1983–87 the wiki is almost exactly 21 days later than GCD on most issues, and for 1988–89 it's two days earlier. That looks like the two sources recording different things (perhaps newsstand versus comic-shop dates) rather than mistakes. I decided **1990 onward is the quality target**, and earlier years are best effort, with GCD's date winning.

The same pass mapped how new-comic day moved over time. In the early 1990s Marvel shipped on Tuesdays and DC on Thursdays; in 1996 both moved to Wednesday. DC switched to Tuesdays from 2020 to 2023. That's why a week in the app runs Monday to Sunday, with each book shown on its real day.

## Steps 7–12: most of the "missing" books weren't really missing

After the wiki, about 840 Marvel issues from 1999–2006 were still undated, so I started pulling random samples and looking at what they actually were. That changed the direction of the whole project.

The samples were full of things like a JC Penney "Vintage Pack" reprint, a facsimile edition, a $1 "Marvel's Greatest Comics" reprint, a promotional comic given away with acne pads, and a handbook of character profiles. In the first sample of ten, only two were new stories.

Nobody picking a week to read through on Marvel Unlimited wants those on the shelf. So I wrote down a rule for what belongs there: **comics people read as stories**. That means priced single issues and collected editions, in English, with new story content. Then I applied it in rounds, with a fresh random sample after each one. In the app, these rules became labels plus the default shelf profile: nothing is deleted, and anyone can show what I hide (see [[Tailoring Your Shelf]]).

```mermaid
flowchart TD
    A[Every DC and Marvel issue in GCD] --> B{Priced, in English,<br/>sold in shops?}
    B -- no --> X[Hidden by default:<br/>free promos, store exclusives,<br/>catalogs, foreign editions]
    B -- yes --> C{Has a new story?}
    C -- no --> Y[Hidden by default:<br/>reprint editions, handbooks,<br/>pin-up books, magazines]
    C -- yes --> S[On the shelf]
```

Every rule went through the same check: what does it catch, and does any of that look like a real story comic? There were plenty of false positives to fix along the way:

- A rule for Target store exclusives also caught *Human Target*.
- The reprint rule caught print editions of digital-first comics like *Injustice* and *Bombshells*. GCD links those as reprints of their digital chapters, but print was their first appearance in shops, so they stay.
- *Titans: Burning Rage* reprints stories that first ran in Walmart-only giants. Since the originals aren't on the shelf, the reprint is where shop readers first saw them, so it stays too.
- A curly apostrophe in "Toys R' Us" let one store exclusive slip past the name rules. Now all quotes are normalized first.

Matching rules got the same treatment. Before a new rule could date anything, I ran it on issues GCD already dates. If it put fewer than about 90% of them in the right week, it was dropped, or its dates went into an "uncertain" tier. One rule, matching annuals named like "Silver Surfer '97", only reached 77.8%, but its misses were one to three weeks off, which still beats any estimate. Those dates show an "uncertain" badge in the app.

![Marvel single issues still without a date after each round: 728, 618, 484, 331, 271](images/undated-by-round.svg)

Some of that drop is newly dated issues and some is items the rules removed. Both were the point: the shelf got more accurate and more useful at the same time.

## Where it ended up

For 1990–2026, counting only books on the shelf:

| Group | Books | With a date |
|---|---|---|
| DC single issues | 31,489 | 99.0% |
| DC collected editions | 7,961 | 99.7% |
| Marvel single issues | 31,236 | 99.1% |
| Marvel single issues, 1998 on | 24,446 | 99.5% |
| Marvel collected editions | 9,336 | 90.7% |

GCD alone dates 80.6% of those Marvel single issues. The Marvel Database takes it to 99.1%, and 187 of those dates carry the "uncertain" badge.

![Undated Marvel single issues by year: mostly under 20 a year, with a spike of 39 in 1996](images/undated-by-year.svg)

The 271 that are left are mostly real books: licensed movie adaptations, graphic novels, and books from imprints like Epic, Malibu and Dabel Brothers, which the wiki covers less well. They still appear on the shelf, in an estimated week with an "estimated" badge. No book is dropped for lack of a date.

## What's still wrong

- About 9% of Marvel collected editions have no firm date. Trades are named and numbered differently across sources, which makes them hard to match.
- 1996 is the weakest year for Marvel singles, with 39 undated.
- The late-shipping runs where GCD and the wiki disagree are unresolved.

Two sources could help later: archived weekly shipping lists from the old comics distributor Diamond, and long-running weekly release lists compiled by fans. Neither has a clean way in yet.

If you know a source for 1990s–2000s release dates that I've missed, or you spot a book in the wrong week, please open a "data-import problem" issue. Corrections that check out can also go back to GCD, so everyone benefits, not just this app.

## Credits and how this was made

Data from the [Grand Comics Database](https://www.comics.org)™ (CC BY-SA 4.0), the [Marvel Database](https://marvel.fandom.com) community (CC BY-SA), [Metron](https://metron.cloud) (CC BY-SA 4.0) and [Comic Vine](https://comicvine.gamespot.com). None of their data is included in Pull List: you download it yourself, and the app builds its database on your computer.

All the analysis was done with read-only queries against the downloaded databases. The charts on this page were made from those query results.

*How this was written: I directed this research and made the calls on what to keep. Claude helped plan the analysis and drafted this page, and Claude Code ran the scripts against the downloaded databases. Every number here comes from those query results.*
