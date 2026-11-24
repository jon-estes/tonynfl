# Vince and Dave's Pool

A clean, simple site with two NFL pools:

- **Pick'em** — confidence-points format: each week a player picks a
  winner for every game and assigns each pick a unique point value (e.g.
  6 points down to 1 point for a 6-game week). Get it right, you win those
  points; get it wrong, you win nothing for that pick. Leaderboard tracks
  points per week and cumulative season points, with dropdowns to see any
  player's picks for any specific week.
- **Eliminator** — double elimination: pick one team a week to win, can't
  reuse a team, and it takes **two** losses to be out. One loss puts a
  player "on notice" (shown in yellow); a second loss eliminates them.
  Leaderboard shows who's still alive / on notice / eliminated, and a
  dropdown shows any player's team grid — every NFL team in color, greyed
  out once that player has used it.

There's also a **Weekly Submissions** page: pick a week, get a clean
printable (or fill-in-on-screen) sheet of that week's Pick'em matchups,
grouped by day, with checkboxes for your picks and a spot for your
confidence points. Submissions go straight to **Netlify Forms** —
right there on the page, no separate Google Form to visit — and (once
you wire up the optional automation below) they land in the
PickemPicks tab automatically.

A **Standings** page gives a season-at-a-glance snapshot: the Pick'em
leaderboard (with each player's single best-scoring week called out),
and the Eliminator alive/on-notice/eliminated groupings — with a link
through to Eliminator's page for the full team-by-team pick history.

A **How To** page walks new players through submitting picks and
reading the site, with room for an embedded video tutorial (set
`howToVideoUrl` in `config.js` once you have one).

The home page is "Welcome to Vince and Dave's Pool" with four cards
linking to Pick'em, Eliminator, Weekly Submissions, and How To.

It's a static site (HTML/CSS/JS) that deploys on Netlify with no backend.
All live data — schedules, results, and everyone's picks — comes from a
Google Sheet you control, so running it week to week is just editing a
spreadsheet, not touching code.

## How it works

- **Pick'em and Eliminator picks are both submitted right on the
  `week.html` print sheet** via **Netlify Forms** — no separate form to
  visit. Below the Pick'em matchups is an Eliminator Pick dropdown; picking
  your name at the top fills in both.
- **Hitting "Review My Picks" doesn't submit right away.** It checks the
  passcode, then takes the player to `review-week.html` — a print-preview-
  style look at exactly what's about to go in (every matchup, pick, point
  value, and the Eliminator pick), with a big **Finalize & Submit** button.
  That's the step that actually sends it to the sheet. "← Back to Edit"
  returns to `week.html` with everything still filled in (picks, points,
  Eliminator pick, even the passcode) — nothing gets submitted until
  Finalize is actually clicked. The in-progress draft lives in the
  browser's `sessionStorage` (cleared once Finalize succeeds), so it
  survives a trip back and forth between the two pages but doesn't linger
  once the tab is closed.
- **One Google Sheet, four tabs** — `Schedule`, `PickemPicks`,
  `EliminatorPicks`, `Content` — each published as a CSV link.
- **The website** fetches those CSV links live in the browser and renders
  both leaderboards (and the rules text). No database, no server, no
  rebuild needed to post new results or edit copy — just edit the sheet.
- **Optional automation** (see below): a free Google Apps Script can pull
  Netlify Form submissions and ESPN's final scores into the Sheet
  automatically, so the whole thing runs itself week to week.

Until you connect a real sheet, the site shows built-in sample data so you
can see exactly how it will look and feel.

## Setup, step by step

### 1. Build the Google Sheet

Create one Sheet with three tabs and these exact headers in row 1:

**Tab: `Schedule`** (shared by both pools)

| week | gameId | away | home | kickoff    | winner |
|------|--------|------|------|------------|--------|
| 1    | 1-1    | KC   | BAL  | Thu 8:20pm | BAL    |

- Team codes are the 2–3 letter codes in `teams.js` (`KC`, `BAL`, `SF`, `NYJ`, etc.), case-insensitive.
- `gameId` just needs to be unique per game.
- Leave `winner` blank until final, then fill in the winning team's code —
  both leaderboards update automatically next page load.
- **Regular-season tie:** type `TIE` into `winner` instead of a team code.
  The automatic ESPN sync (below) doesn't write this in for you — it skips
  tied games entirely, so type `TIE` in by hand whenever one happens. The
  site then shows that game as a neutral push everywhere (never red/green):
  in Pick'em, nobody's confidence points score on it (0 for everyone, shown
  as "TIE" instead of a win or loss); in Eliminator, a tied pick doesn't
  cost a player one of their two lives — they survive the week clean, same
  as a win, just without "winning" it.

**Tab: `PickemPicks`** — ideally *is* your Pick'em Google Form's response
tab (rename/reshape columns to match):

| player | week | gameId | pick | points |
|--------|------|--------|------|--------|
| Jon    | 1    | 1-1    | BAL  | 6      |

- `points` is the confidence value that player assigned to that pick for
  that week (highest = most confident). Points always come off the top of
  a fixed 1-16 scale, not 1-up-to-however-many-games-are-that-week: a full
  16-game week uses every value 1-16, but a 14-game week uses 3-16 (skipping
  1 and 2 entirely), so "16" always means the same thing — your single most
  confident pick — no matter the week's game count. The print sheet's point
  dropdown enforces both this range and no-repeats automatically; if you're
  ever entering picks by hand instead, it's worth a quick eyeball check
  each week (or a `COUNTIFS` validation formula in the sheet).
- A pick only earns its `points` value if `pick` matches that game's
  `winner` in the `Schedule` tab; otherwise it earns 0 for the week and
  season totals, though the assigned value still displays so players can
  see what they risked.

**Tab: `EliminatorPicks`** — same idea, for the Eliminator form:

| player | week | team |
|--------|------|------|
| Jon    | 1    | BAL  |

One row per player per week — just the team they're picking to win that
week. No `gameId` needed; the site matches the team to that week's game
in `Schedule` automatically to check the result.

If a player has no eligible team left to pick in a given week, add a row
for them with `team` set to the special value `MISS` — the site treats
that as an automatic loss for that week, per the "no teams available =
loss" rule.

**Tab: `Content`** — this is what makes the rules text and homepage
blurbs editable without touching code:

| key | text |
|-----|------|
| home_pickem_summary | This pool is for all playoff games... |
| home_eliminator_summary | $25 buy-in. Double elimination... |
| pickem_rules | This pool is for all playoff games... |
| eliminator_rules | $25 buyin, prize determined on entries... |

- `home_pickem_summary` / `home_eliminator_summary` are the short blurbs
  on the two homepage cards.
- `pickem_rules` / `eliminator_rules` are the full rules text shown on
  each pool's own page.
- Any row you leave out of the sheet just falls back to the built-in
  default text, so you only need to add rows for what you want to change.
- **Formatting a cell**: a blank line starts a new paragraph. A line
  starting with `- ` becomes a bullet. A line starting with two spaces
  then `- ` becomes a sub-bullet (nested under the bullet above it). In
  Google Sheets, press **Alt+Enter** (Windows) or **Option+Return** (Mac)
  inside a cell to add a line break without leaving the cell — that's how
  you get multiple paragraphs/bullets into one `text` cell.

### 2. Publish each tab as CSV

For **each** of the four tabs: File → Share → Publish to web → choose
that specific sheet/tab → format **CSV** → Publish → copy the link.

### 3. Wire up `config.js`

```js
scheduleCsvUrl: "...",
pickemPicksCsvUrl: "...",
eliminatorPicksCsvUrl: "...",
contentCsvUrl: "...",
```

Also set `siteName`, `season`, `currentWeek`, and `players` (the final
roster — this drives the Name dropdown on the weekly submission sheet).
`pickemFormUrl` / `eliminatorFormUrl` are legacy and unused now that both
pools submit through the same embedded Netlify Form on `week.html`.

### 4. Deploy to Netlify

Drag this whole folder onto [app.netlify.com/drop](https://app.netlify.com/drop), or connect it as a Git repo in Netlify (no build command needed, publish directory is `.`).

### 5. Weekly routine

1. After games finish, fill in `winner` in the `Schedule` tab.
2. That's it — both leaderboards, the Pick'em player detail view, and the
   Eliminator team-availability grid all recompute automatically.

(Steps 1–2 above happen automatically once you set up the optional
automation below — see "Automating submissions & scores.")

## Automating submissions & scores (optional)

Everything above works with zero automation — you just type into the
Sheet. But two parts of that weekly routine can run themselves for free,
using a small script that lives inside the Google Sheet itself (Google
Apps Script — no separate hosting, no cost, no credit card):

1. **Pick'em submissions → PickemPicks tab, automatically.** Right now,
   when someone submits picks on `week.html`, Netlify stores that
   submission in its own dashboard. This automation has Netlify notify
   your Sheet the instant a submission comes in, and the Sheet adds the
   row itself.
2. **Final scores → Schedule tab's `winner` column, automatically.** A
   timer inside the Sheet checks ESPN's public scoreboard once an hour
   and fills in `winner` for any finished game it can match up. (There's
   no official free NFL scores API — this uses the same public,
   unofficial endpoint a lot of hobby scoreboards use. If it ever breaks,
   you just fall back to typing winners in by hand like before.)

I've included `apps-script.gs` alongside this project — open it, copy
everything in it, and follow these one-time steps:

**A. Paste the script into your Sheet**

1. Open your Google Sheet → **Extensions → Apps Script**.
2. Delete anything in the default `Code.gs` file, paste in the full
   contents of `apps-script.gs`, and save (Ctrl/Cmd+S).

**B. Turn on automatic score syncing**

1. In the Apps Script editor, pick `setUpScoreSyncTrigger` from the
   function dropdown at the top, then click **Run**.
2. The first time, Google will ask you to authorize the script (it needs
   permission to edit your own Sheet and to fetch a URL) — click through
   the prompts and allow it.
3. That's it — it now checks ESPN every hour and fills in winners on its
   own. No need to run anything again.

**C. Turn on automatic Pick'em submission syncing**

Two ways to do this — **use the polling method (C2)**. The webhook
method (C1) is documented for completeness, but Netlify's outgoing
webhook has to wait on Apps Script's Web App URL, which always answers
via a redirect that Netlify won't follow; Google's own front-end adds
enough latency variance to that round trip that Netlify intermittently
times out and retries — sometimes several times for one real
submission — which is what repeatedly disabled the notification during
testing. Polling avoids that entirely by having Apps Script call OUT to
Netlify on its own schedule instead of Netlify calling IN.

**C1. Webhook method (not recommended — kept for reference)**

1. In the Apps Script editor: **Deploy → New deployment**.
2. Click the gear icon next to "Select type" → choose **Web app**.
3. Set **Execute as: Me**, **Who has access: Anyone**, then **Deploy**.
4. Authorize it if asked, then copy the **Web app URL** it gives you.
5. Go to your Netlify site → **Site settings → Forms → Notifications →
   Add notification → Outgoing webhook**.
6. Set **Event to listen for: Form submission**, **Form: picks**, and
   paste the Web app URL from step 4 as the **URL to notify**. Save.

**C2. Polling method (recommended)**

1. Netlify → click your account avatar (top right) → **Applications →
   Personal access tokens → New access token**. Name it anything (e.g.
   "Apps Script Sync"), generate it, and copy the token — Netlify only
   shows it once.
2. Netlify → your site → **Site settings → General → Site details** →
   copy the **Site ID**.
3. In the Apps Script editor, click the gear icon in the left sidebar
   (**Project Settings**) → scroll to **Script Properties** → **Add
   script property**, and add two:
   - `NETLIFY_TOKEN` = the token from step 1
   - `NETLIFY_SITE_ID` = the Site ID from step 2

   (These go in Script Properties, not in `apps-script.gs` itself, so the
   token isn't sitting in plain text in code you might paste or share
   elsewhere.)
4. Back in the function dropdown, pick `setUpNetlifyPollingTrigger` and
   click **Run**. Authorize it if asked (first time only).
5. That's it — it now checks Netlify for new submissions every minute and
   syncs them in, no webhook involved. If you'd previously set up C1, you
   can leave that notification disabled in Netlify (or delete it) — it's
   no longer needed either way.

From then on, submitting the print sheet on `week.html` adds a row to
PickemPicks (and EliminatorPicks, if they made a pick) within about a
minute.

**One submission per player per week — no resubmitting.** Once someone
submits, their name shows as `(Already Submitted)` and can't be selected
again on `week.html` for that week — this is enforced both in the page
itself and, for real, on the server (`apps-script.gs` rejects a second
submission for a player/week even if someone bypasses the page). If a
player needs to change something after submitting, delete their rows for
that week from `PickemPicks` and/or `EliminatorPicks` in the Sheet — the
next time they load `week.html`, their name unlocks automatically and
they can submit fresh.

**Notes / limits:**

- Netlify's free plan includes 100 form submissions per month across the
  whole site — plenty for a friends-and-family pool, but worth knowing.
- The ESPN endpoint is unofficial. It's reliable in practice but not
  guaranteed by ESPN, so treat it as a convenience, not a dependency —
  you can always fill in `winner` by hand if a game doesn't sync.

**D. Picks lock automatically — no manual step needed**

Picks for a week close at a fixed time **that week's Thursday, Pacific
Time** — no deadline column to maintain by hand, computed automatically
from that week's games in the Schedule tab. The hour itself changed
starting **Week 4**: Weeks 1-3 locked at **12:00 AM**, and Week 4
onward locks at **1:00 PM** (per Commissioner Vince). This is keyed by
week number — `thursdayLockHour()` in `shared.js` / `thursdayLockHourGs()`
in `apps-script.gs` — rather than by today's date, since Weeks 1-3
already locked under the old rule before the change was made; if the
cutoff time ever changes again, bump the week number and hour in both
of those functions (keep them in sync with each other).

**One-off early cutoffs:** `WEEK_LOCK_OVERRIDES` in `shared.js` replaces
the Thursday lock for a single week (Week 12, 2026: Wednesday Nov 25 at
4:00 PM PT because of the Wednesday game). The site shows a yellow "Early
deadline" notice on the home page, the ticker, Weekly Submissions, and the
pick sheet, and it re-checks the clock when Submit / Finalize is clicked.
This override is website-only: the Apps Script still uses its normal
Thursday rule, so it would only catch a submission sent straight to the
script, bypassing the site.

(An earlier version tried locking 1 hour before each week's first
kickoff instead; that depended on correctly parsing the Schedule tab's
"kickoff" column, which turned out to be fragile — Google Sheets
silently returns either a plain string or a real Date object there
depending on cell formatting, and that mismatch caused a real
production incident where several players' picks were wrongly
rejected. Went back to the simpler fixed-Thursday rule to avoid that
whole class of bug.) This is enforced in two places:

- **On the website** (`week.html`): once the deadline passes, the print
  sheet disables its Submit buttons and shows a "🔒 Picks Locked" message.
- **In the Apps Script** (`doPost`): rejects any late submission outright,
  even one sent straight to the Web App URL bypassing the website —
  see `getWeekDeadline()` near the bottom of `apps-script.gs`.

Only one thing to keep in sync if you ever reuse this for a new season:
`SEASON_YEAR` at the top of `apps-script.gs` must match `POOL_CONFIG.season`
in `config.js` on the website — both are used to figure out the real year
for schedule dates like "Thu Dec 10" (the Schedule tab doesn't store a
year, since the season crosses New Year's).
- Eliminator picks made on `week.html` land in the `EliminatorPicks` tab
  the same way Pick'em picks land in `PickemPicks` — same submission,
  same sync.

**E. Passcodes — stop people submitting under someone else's name**

Everyone now needs their own 4-digit passcode to submit on `week.html`,
checked live (before it'll let anyone hit Submit) against a code that
lives ONLY in your Google Sheet — never in `config.js` or any other file
a browser can see, so nobody can view-source their way to someone else's
code. One-time setup:

1. Add a new tab to your Sheet named exactly `PlayerCodes`, two columns:
   `Player` (must match a name in `players` in `config.js` exactly) and
   `Code`. I generated a starting set of random codes for the current
   roster — see the `PlayerCodes.csv` file sent alongside this — just
   paste those two columns straight into the new tab. **Send each person
   their own code separately (text, not the group chat) so it stays
   private.**
2. If you haven't already deployed `apps-script.gs` as a Web App (the
   polling method above, C2, doesn't require this — only the webhook
   method, C1, does), do it now: **Deploy → New deployment** → gear icon
   → **Web app** → **Execute as: Me**, **Who has access: Anyone** →
   **Deploy**. Authorize it if asked, then copy the **Web app URL**. If
   you'd already deployed one (for C1), instead create a new **version**
   of that same deployment (**Deploy → Manage deployments → pick it →
   Edit (pencil) → Version: New version → Deploy**) so the existing URL
   stays valid and just picks up this new code.
3. Paste that URL into `config.js` as `passcodeCheckUrl` (it's `null` by
   default). Re-upload the site to Netlify.

**Until step 3 is done, `passcodeCheckUrl` is `null` and the passcode
field only checks that 4 digits were typed — it does NOT verify they're
correct.** That's intentional, so the page still works while you're
setting this up, but it means passcodes aren't actually enforced yet.

To change someone's code later (they forgot it, or you suspect it leaked),
just edit their row in the `PlayerCodes` tab — takes effect on their very
next attempt, no redeploy needed.

## History page (`history.html`)

The pool's Hall of Fame — champions back to 1989, all-time records, and
two leaderboards ("Times in the Money" and "Times High Week"). Transcribed
from the pool's own record books, not pulled from a Google Sheet, since
it only changes once a year and isn't the kind of thing that needs
real-time syncing.

**`foundedYear`** in `config.js` (currently `1989`) is what makes the
header everywhere on the site say "Nth Year" automatically, and what
titles the History page — bump `season` each year in `config.js` like you
already do, and the year number takes care of itself. No other edit
needed for that part.

**To add a completed season to the History page**, open `history-data.js`
and:

1. Add one row to `HISTORY_CHAMPIONS` for the season that just wrapped
   (1st/2nd/3rd place + that season's High Week winner).
2. Update `HISTORY_LATEST_PAYOUT` to that season's actual payout amounts
   — it drives the podium card near the top of the page.
3. If any record in `HISTORY_RECORDS` got broken, update it there and
   move the old value down into `HISTORY_OLD_RECORDS` so it stays on the
   books as a retired record instead of just disappearing.
4. Bump anyone's count in `HISTORY_ALL_TIME_MONEY` (top 3 finish) or
   `HISTORY_ALL_TIME_HIGH_WEEK` (took High Week) for that season.

Every array has comments above it in the file explaining its shape. The
page itself needs no code changes — it just re-renders from whatever's in
that file.

## Eliminator logic notes

- **Double elimination**: a player is only fully **eliminated** after
  their *second* losing pick. After the first loss they're marked
  **"On Notice"** (yellow chip) — still alive, one mistake from being out.
  Their leaderboard row shows "Eliminated — Week X" once the second loss
  lands.
- **"Used" teams** (greyed out in the team grid) are every team that
  player has ever picked, win or lose — since the rule is you can't pick
  the same team twice regardless of outcome.
- A `MISS` row in `EliminatorPicks` (see above) auto-counts as a loss for
  that week, per the "no teams available = loss" rule.
- If multiple players go out in the same week with the same loss count,
  they're tied for last — per your rules that's a split of the jackpot.
  That's a judgment call for you as commissioner; the leaderboard groups
  eliminated players by the week they went out so it's easy to see who to
  split with.

## Home page

The home page (`index.html` + `mockhome.js`) leads with:

- **Pool Pics**: anyone can upload photos/videos (Cloudinary upload
  widget, same account as the clementinexiong.com album). The newest 6
  rotate in a big featured frame; older ones are under "See all". The
  list of photos is stored by `netlify/functions/pool-photos.mjs` in
  Netlify Blobs (that's why there's a `package.json`). To remove a photo,
  set a `PHOTO_ADMIN_KEY` environment variable in Netlify, redeploy, open
  `/?admin=1`, and use the Remove button.
- **Leaderboard** with week-over-week movement, a **pick-lock countdown**
  with who still hasn't submitted, and an **Eliminator** survivors card.
- **Press Box**: headlines and trash talk written automatically from the
  sheet (week winner, big movers, upsets, lone wolves, bad beats, streaks,
  Eliminator knockouts), plus a scrolling ticker.
- **The Chase** chart and **season superlatives**.

The previous home page (intro video + tiles) is kept at `/old`
(`old.html`) in case you want it back: copy it over `index.html`.

## Files

- `index.html` — home page (Pool Pics, leaderboard, Press Box, stats)
- `mockhome.js` — the Press Box engine that writes the home page's headlines
- `old.html` — the previous home page (intro video + five cards), kept at `/old`
- `pickem.html` — Pick'em leaderboard + player picks dropdown
- `eliminator.html` — Eliminator leaderboard + player team-grid dropdown
- `schedule.html` — list of weeks, links into the print sheets
- `week.html` — one week's printable/fillable Pick'em matchup sheet + form link
- `review-week.html` — "one more look before it's final" page between Submit and the real sheet write (see "How it works" above)
- `history.html` — Hall of Fame page: champions back to 1989, all-time records, leaderboards
- `history-data.js` — **the file you edit** to update history.html each year (see below)
- `config.js` — **the file you edit**: sheet links, form links, season info
- `teams.js` — NFL team names/colors
- `shared.js` / `style.css` — site logic and styling, no edits needed

## Notes

- This covers the **Pick'em and Eliminator** pools as described. If you
  also want the **Playoff Pool** (confidence points 1–13, Super Bowl
  tiebreaker) or the **Playoff Team Pool** (random-draw team ownership)
  built out as additional pages once the regular season wraps, just say
  the word — both fit the same Google Sheet + Netlify pattern.
- **Submit buttons**: the leaderboard pages (Pick'em / Eliminator) stay
  view-only, no submit button, per your original request. Both Pick'em
  and Eliminator picks are submitted together right on the **Weekly
  Submissions** page (`week.html`) via an embedded Netlify Form — check
  your teams, fill in points, pick your Eliminator team, pick your name,
  hit "Submit My Picks."
- **All fields are required**: the sheet won't submit unless every game
  has a team checked and a point value assigned, and (for anyone who
  isn't pickem-only) the Eliminator pick is filled in too — no partial
  sheets. If something's missing, the page highlights exactly which games
  and/or the Eliminator pick still need attention and scrolls to the
  first one, right in the browser before it ever hits the Sheet. This is
  a front-end safeguard (nothing server-side blocks an incomplete
  submission), so it only applies to people using the page normally.
- **Passcodes**: every player needs their own 4-digit passcode to submit,
  so nobody can turn in picks under someone else's name — see
  "Automating submissions & scores" above (section E) for the one-time
  setup and where the codes actually live.
- **Eliminator double entries**: if a player is running two Eliminator
  entries at once, add their exact name (matching `players` in
  `config.js`) to `eliminatorDoubleEntryPlayers` in `config.js`. That
  player's Weekly Submissions sheet then shows a second Eliminator
  dropdown ("Entry 2") with its own independent "already used" team
  tracking. Their 2nd entry is stored in the `EliminatorPicks` sheet under
  the name `"PlayerName (Entry 2)"` and shows up everywhere on the site
  (Eliminator page, Standings) as its own separate entrant — no other
  setup needed.
- **Pick'em-only players**: if a player only plays Pick'em and skips
  Eliminator entirely, add their exact name (matching `players` in
  `config.js`) to `pickemOnlyPlayers` in `config.js`. Their Weekly
  Submissions sheet then shows only the Pick'em matchups — no Eliminator
  Pick section at all — and since they'll never have any Eliminator picks
  on file, they automatically don't show up anywhere on the Eliminator or
  Standings pages either. Leave the array empty if everyone plays both
  pools.
- **Eliminator-only players**: the mirror image — if a player only plays
  Eliminator and skips Pick'em entirely, add their exact name to
  `eliminatorOnlyPlayers` in `config.js`. Their Weekly Submissions sheet
  then shows only the Eliminator Pick section (with a short note where
  the Pick'em matchups would be) and they automatically don't show up on
  the Pick'em leaderboard or the Pick'em part of Standings, same
  reasoning as pickemOnlyPlayers above. Leave the array empty if everyone
  plays both pools.
- **Home page hero** is the stadium photo you sent over
  (`assets/hero-stadium.jpg`) — swap that file (same filename) any time
  you want a different banner image; no code changes needed.
- **Pool card art** on the home page (`assets/pickem-icon.png` and
  `assets/eliminator-icon.png`) are transparent PNGs, so they drop cleanly
  onto the white background — swap those files (same filenames) any time.
- **Favicon**: a football icon (`favicon.svg` + PNG/ICO fallbacks) is
  wired into every page's browser tab.
- **Theme**: every page runs on the same clean white background (green
  accents on Pick'em, fire/orange on Eliminator, blue on Standings/Weekly
  Submissions, purple on How To). Pick'em and Eliminator's HTML/CSS still
  has an unused "immersive stadium photo" dark theme underneath (from an
  earlier design with a Vince's-View/Dave's-View toggle) — it's just not
  wired to anything anymore, so it's safe to ignore or rip out later.
  The choice is remembered per-browser (saved to `localStorage`).
- **Rules text and homepage blurbs are now editable** — see the `Content`
  tab above. Until you wire one up, everything shows the same text as
  before.
