# Disney+

Written on 2026-12-03 after the owner reported a "weird arrow" at the left
that keeps taking the highlight and does nothing.

Independent work. Not affiliated with, endorsed by or supported by Disney.
The site's name is used only to say which website this file is for.

## What was wrong, measured

On the home page every row of cards, and the big carousel at the top, has a
"left arrow" and a "right arrow" button: tall strips 56 pixels wide at the
row's ends, the left one lying over the edge of the first card. Crumpet Browser's
generic mode took them for ordinary stops, so Down from the carousel landed
on the row's left arrow and not on its first card. While a row is at its
start the site marks its left arrow disabled (`aria-disabled="true"`), so
pressing it did nothing.

## What it says

| In the profile | What it is for |
|---|---|
| `match.hosts` | The site, with and without `www`. Nothing else of the company's |
| `focus.scrollPrevious`, `focus.scrollNext` | The rows' and the carousel's own arrows. Never highlighted; pressed for the person when Left or Right runs out. A disabled arrow is never pressed |

Nothing else: the rest of the site is driven by Crumpet Browser's generic mode.

## Evidence

`outline.txt`: the home page, signed in, captured on 2026-12-03 and trimmed
to the carousel's arrows and one row with its arrows. Checked to hold no
names, titles, addresses or account details.

## What was tested

By script, with Crumpet Browser 0.3.36's code, signed in (the owner signed in
himself on 2026-11-22), the profile placed in the data folder's own
`profiles` folder, on 2026-12-03:

- Home page: Down from the carousel's button goes to the row's first card,
  not to the arrow. Left on the first card stays there. Right walks the
  whole first row (30 cards) to its last card, and one more Right stays
  there; Left walks back. The highlight never landed on an arrow. Up returns to the carousel,
  where Left turns it to the previous slide (its arrow pressed for the
  person).
- A title's page (episodes, season list): it has no such arrows; nothing
  changes there.

Without the profile, the same run went Down onto the carousel's left arrow
and then onto the left arrow of the first row, and Left did nothing there.

**Not tested:** by a person with a remote; the other pages of the site (search, the brand pages, the lists).
