Pull List shows what's in the data you give it. It doesn't decide for you what counts as a comic: everything your data sources contain for the publishers you've set up is imported, and **you choose what shows on your shelf**.

> This is how the first release will work. There's nothing to download yet.

## Labels: what each item is

During import, Pull List gives every item labels. Labels describe things; they never delete anything.

| Label | Examples |
|---|---|
| Language | English, French, Spanish and so on (from GCD) |
| Format | Single issue, collected edition, magazine |
| Promo or giveaway | Free Comic Book Day issues, samplers, free previews |
| Catalog | Previews and other order catalogs |
| Store or subscription exclusive | Walmart and Target packs, Loot Crate editions |
| Toy, food or product tie-in | Comics packed with action figures, cereal or DVDs |
| Custom comic | Comics made for a brand's promotion |
| Reference or non-story | Handbooks, encyclopedias, guides, pin-up and art books |
| Reprint edition | Single issues where every story is a reprint |
| Duplicate edition | Director's Cuts that repeat the regular issue, later printings |
| Kids' magazine | Magazine-format kids' publications |
| Foreign or co-publisher edition | Editions from a publisher's foreign arms or shared imprints |

Imprints (Vertigo, MAX, Malibu/Ultraverse and others) are tags too.

Every issue page shows its labels and why each one was given, for example "store exclusive: the notes say Walmart exclusive".

## Shelf profiles: what you want to see

A shelf profile is a saved set of choices: which languages, publishers, formats, labels and imprints show. Pull List comes with two:

- **Story comics** (the default): comics people read as stories. These are my own choices; [[My Shelf]] lists them and explains why.
- **Everything**: every item in your data, with its labels shown as badges.

To make your own, duplicate a profile and change anything you like. You can switch profiles at any time, and each comic shop save slot can use its own, so a 1986 run can show newsstand oddities while your Browse shelf stays tidy.

Profiles are small files you can export and share. They hold only your choices, never comic data.

## Quick filters

The shelf's filter panel has a toggle for each label and language, with a count for the week you're looking at. Use them to peek at what's hidden without changing your profile.

## Hidden doesn't mean gone

Hidden items stay in your database. Search still finds them and marks them "hidden by your profile", and switching profiles is instant, with no re-import.

## Other languages and publishers

Language is just a filter. Publishers are set up with small config files, so if you add one for a French publisher, say, and turn French on in your profile, those books show up like any other.

Release dates work the same way for everything. But the research on [[How Release Dates Were Rebuilt]] only checked English-language DC and Marvel books from 1990 on, so expect more "estimated" badges elsewhere.

## When a label is wrong

Labels come from patterns in the data: names, notes, prices and the kinds of stories GCD lists for an issue. They're tuned for DC and Marvel from 1990 on and will sometimes get things wrong. The patterns live in a rules file rather than in the app's code, so they're easy to fix. If you spot a mistake, please open a "data-import problem" issue.
