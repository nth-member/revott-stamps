# REVOTT stamps

**Feed items stamped onto a (Y, X) of REVOTT; before the feeds, GDELT's day sources.** Served at
https://nth-member.github.io/revott-stamps/.

A pair reads one TNLDY:

    Z = Ztp + Uy·Y + Ux·X      REVOTT's setting: Ztp = 14160, Uy = Ux = 100 days

and the variac ε, in X units, is a window of ±Ux·ε TNLDY about it. An item of the knowledge-server feeds is
stamped onto the pair when its own TNLDY — its instant on the chosen clock, read from Nsukka on the Yg clock —
lies in the window:

    |Z(item) − Z(pair)| ≤ Ux·ε

At Ux = 100 days, 0.01 X is one day; 0.0001 X, the last digit of a key, is 14.4 minutes. The variac runs from one second to five
days. Y is a value, a range with a step, or REVOTT's 550 keys; X is one key, a range of keys, a layer (seals,
trumpets, vials, horns; hidden, revealed or both) or all 550 keys. Every pair is stamped, once per distinct Z;
pairs that read one Z share their items (in REVOTT's setting, those on one level line Y + X = constant), and
each remains its own reading.
A stamp records what fell in the window, and nothing more.

## GLOBAL

The page has two tabs. STAMP stamps with REVOTT's setting. GLOBAL has the same Y, X, clock, variac, feeds and
STAMP button, with the turning point Ztp, the unit of Y, Uy, and the unit of X, Ux, set above them, each on its
own. Each unit is 100 days (REVOTT's), 360 days (yJ), 17640/48.3 days (yG) or any positive number of days, a
decimal or a ratio. A link to a GLOBAL request opens on the GLOBAL tab.

Y, X and the keys are never altered; Ztp and the units only place them in time. A request carries `"ztp"`,
`"unit_y"` and `"unit_x"` (strings, exact) only when they differ from REVOTT's, so a request in REVOTT's
setting, and its record, are as before. An older `"unit"` sets both units. The variac's ε is counted in X
units: it keeps its window in time when Ux changes, and ε follows Ux. Ztp, like each unit, is a decimal or a
ratio (`"74280/7"`), so a turning point without a finite decimal is kept exact. With Y stepped by δ, ε = (Uy/Ux)·δ/2
tiles time.

## The clock

TNLDY is read from Nsukka (WAT, UTC+01:00) on the MDQNM engine's own year, Yg = 17640/48.3 days, laid on
Nsukka's calendar from 1 December 00:00 and recalibrated at every Yg year:

    TNLDY(t) = (yG − 1969)·Yg − 340 + (t − 1 December of yG − 1, 00:00 Nsukka) / day

`docs/nsukka-yg-clock.js` and `stage/nsukka_yg_clock.py` are the clock, the same files as on the other sites.
Because the stamp is compared in TNLDY, a window that meets a recalibration needs no special case: TNLDY
passed over holds no item, and TNLDY met twice holds the items of both instants.

## Each item's instant

An item has up to three clocks: the time its article page states (its schema.org `datePublished`, the
`article:published_time` meta tag, or a `<time>` element), the time its feed states, and the moment it was
first seen here, which bounds both from above. The reconciled clock takes, in order:

| | |
|---|---|
| `p` | the page's stated time, given with its zone and not after the item was first seen |
| `f` | the feed's stated time, not after the item was first seen |
| `d` | the feed's time, from a source whose feed gives only the day (most items at 00:00 or 12:00:00) |
| `s` | the moment the item was first seen, when no stated time stands |

When the page's and the feed's times differ by a whole number of hours, one of them is local time written as
UTC; for a publisher east of UTC, where nearly every source here is, that one reads late, and the earlier is
taken (Anadolu's pages read 3 hours late, The Diplomat's 9, for example). A page time with no zone that
disagrees with the feed's otherwise yields to it. The page can also stamp on one clock alone: the page's, the feed's or first seen.

## NULL is never zero

The feeds are read every 15 minutes while the reading computer runs. A source counts as **covered** for a
window only when a reading of it reached back across the whole window; **partly** when one reached into it;
otherwise **NULL**: nothing from it is not a zero. Every stamp lists its sources in these three groups. A
window not yet closed is **pending**, and one entirely ahead is **ahead**.

## Before the feeds: GDELT's day sources

From 2013-04-01 00:00 Nsukka until the feeds' first reading (2026-09-28 05:32 Nsukka), the archive is GDELT's
day sources ([nth-member/gdelt](https://nth-member.github.io/gdelt/)): for each day, the 250 most-cited source
URLs by GDELT's article counts, one per domain and per path. GDELT dates them by the day it ingested its
archive, so this tier is read at day precision. A window is filled with every Nsukka day it touches before the
first reading: GDELT's date laid on Nsukka's calendar day, as REVOTT reads it. A day's sources are that day's,
not items timed within the window, and they are one list per day, whatever feeds are chosen. The stamp
records the days; the page loads each day's sources from the GDELT site.

The tier is reported beside the feeds as one more source, `gdelt`:

- **covered** when the whole window lies in the tier, on days GDELT published;
- **partly** when the window reaches past the tier, or over a day GDELT never published (24 days, listed in
  `docs/data/index.json`);
- **NULL** when GDELT published none of the days the window touches.

Before 2013-04-01 GDELT carries no source URLs, and there is no archive: a window there is **before the
archive**, and one that begins there is **partly before the archive**.

## Standing requests

`requests.json` lists standing requests: `{id, title, request}`, a request being exactly what the page sends.
After each refresh, every pair whose window ended a day before the archive's as-of is stamped, once, and the
record is appended to `docs/stamps/<id>.json` with the as-of it was made at. Records are not rewritten; items
arriving later belong to a later reading.

## How it is kept

| | |
|---|---|
| `stage/history.py` | keeps every JOMO SFO-WAM feed snapshot: those made on this computer from that repository's reflog, those made on GitHub (since 2026-11-03) from its 30-day log, `feeds/history/` — so a snapshot taken while this computer sleeps is kept when it wakes |
| `stage/pagetime.py` | reads each article page once for the time it states: this project's user agent, robots.txt obeyed, one request per site every two seconds, a site that refuses left alone; Google News links lead to Google and are not read |
| `stage/archive.py` | one instant per item, filed on Nsukka's days in `docs/data/days/`, with the index, the sources, their coverage and REVOTT's 550 keys; the index also holds the GDELT tier's first and last days and the days GDELT never published |
| `stage/standing.py` | the standing requests' records |
| `stage/stamp.py` | the stamp, exactly: the reference for `docs/stamp.js` |
| `stage/refresh.sh [--push]` | all of the above; commits only `docs/data` and `docs/stamps`, one rolling commit per Nsukka day |

On the reading computer, every 15 minutes:

    5-59/15 * * * * $HOME/revott-stamps/stage/cron.sh

Local paths are read from the untracked `.paths.json` (`history`, `jomo`, `revott`, `gdelt`). The public archive holds
each item's headline, link, source and times — no summaries.

## Fidelity

`tests/fidelity.mjs` runs thirty-one requests through the browser's `docs/stamp.js` and the reference
`stage/stamp.py`. It compares the records byte for byte, SHA-256 included: 31/31 identical. The requests are:

- single pairs on every clock, a one-second window, and a pair whose TNLDY is passed over;
- the 55,550 pairs of Y 82.30 … 83.30 by 0.01 against all 550 keys, and the 550 keys against the trumpets;
- in the GDELT tier, a pair on two GDELT days, a window across the first reading, windows over and around
  days GDELT never published, and one partly before the archive;
- Y 24.50 against all 550 keys, and the 550 keys against X −16.5721;
- under GLOBAL: both units at 17640/48.3, 360 and 365.25 days; Ztp = −5000.5 and 20800; REVOTT's setting
  written out; Uy alone and Ux alone; Uy = 360 with Ux = 8400/23; Uy = 360 with Ux = 100 in the feed era; and
  an older single `"unit"`;
- Ztp written as a ratio: 74280/7 with both units 1000/7 (SHULAM-THE-QUEEN.1000D/7), in the feed era and in the
  GDELT tier; −74280/7; and 582120/48.3 (33 Yg), a ratio of decimals.

    node tests/fidelity.mjs

## Refreshing the sites

One command, on the computer that keeps the sites, refreshes every 3PP-NOAH site whose data changes: JOMO
SFO-WAM's feeds, REVOTT stamps, then GDELT into the GDELT day sources, REVOTT, the nth member,
H-Gematria/ASCII and IPPROTO.

```bash
cd ~ && ./refresh-all.sh --push     # refresh and publish every updatable site
cd ~ && ./refresh-all.sh            # refresh and commit, push nothing
cd ~ && ./refresh-all.sh --check    # what GDELT has that is new; changes nothing
```

JOMO SFO-WAM's feeds also refresh themselves every 15 minutes, on GitHub; REVOTT stamps every 15
minutes from the author's computer's cron.

## The nth-member sites

| site | repository | what it is |
|---|---|---|
| https://nth-member.github.io/revott/ | nth-member/revott | REVOTT atop GDELT: the field at every node of an instance |
| https://nth-member.github.io/gdelt/ | nth-member/gdelt | what GDELT was reading on a given day |
| https://nth-member.github.io/member/ | nth-member/member | the nth member: REVOTT's numerator, its introspection and its journal |
| https://nth-member.github.io/gematria/ | nth-member/gematria | H-Gematria/ASCII: the two name-value programs in the browser |
| https://nth-member.github.io/alien-corridor/ | nth-member/alien-corridor | the Alien Corridor Support System (MDQNM engine) in the browser |
| https://nth-member.github.io/gigaspeak/ | nth-member/gigaspeak | Gigaspeak: ASCII carried in colour, the speaker, the URL builder and the Communicator |
| https://nth-member.github.io/tsots_value_equation/ | nth-member/tsots_value_equation | the TSOTS value equation: a synthetic simulation of the Shula, run in the browser |
| https://nth-member.github.io/ipproto/ | nth-member/ipproto | IPPROTO: the 256 IP protocol numbers in 13 categories, a capture reader and a packet bridge |
| https://nth-member.github.io/revott-stamps/ | nth-member/revott-stamps | REVOTT stamps: feed items stamped onto a (Y, X) within a variable window |
| https://nth-member.github.io/solid-stamp/ | nth-member/solid-stamp | SOLID STAMP: a notification at every TNLDY that matches SFO-BBs, with its digest |
