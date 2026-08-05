# public/ — standalone explainer pages

Self-contained HTML explainers. Not part of the MissionPlanner build; nothing in
`MissionPlanner.csproj` references this folder. Open directly in a browser — no
server, no build step, no external assets (CSP-safe: all CSS/JS inline).

| File | Language |
| --- | --- |
| `takeoff-angle.html` | English |
| `takeoff-angle-uk.html` | Ukrainian |

Both are the *same* page: identical geometry, identical JS model, only the strings
differ. **If you change the model in one, change it in the other** — there is no
shared source. Verify with the headless check at the bottom of this file.

---

## takeoff-angle.html — what it documents

**Question it answers:** why the flight-plan grid's `Angle` column reports the wrong
climb angle for WP1 when a fixed-wing mission starts with a catapult launch + `TAKEOFF`.

### The mechanism (verified against the code)

`FlightPlanner.setgradanddistandaz()` — `GCSViews/FlightPlanner.cs:6363`, called from
`GCSViews/FlightPlanner.cs:1463` right after `WPOverlay.CreateOverlay()` rebuilds the
overlay. It walks `WPOverlay.pointlist` two points at a time:

```csharp
double height   = lla.Alt - last.Alt;
double distance = lla.GetDistance(last);
double grad     = height / distance;
Cells[Angle.Index].Value = ((180.0/Math.PI) * Math.Atan(grad)).ToString("0.0");
```

`null` entries are `continue`d **without advancing `last`**. So a row's Angle is measured
from the nearest *preceding row that has coordinates*, falling back to Home.

How `TAKEOFF` lands in `pointlist` — `ExtLibs/Maps/WPOverlay.cs:28` `CreateOverlay()`:

- `TAKEOFF` (22) is `< MAV_CMD.LAST` and matches none of the special branches, so it falls
  to the generic `else` at **`WPOverlay.cs:228`**.
- **No lat/lon** → `pointlist.Add(null)` at **`WPOverlay.cs:241`**. Row is skipped; `last`
  stays Home at ground level. WP1's angle is measured from Home.
- **lat/lon = Home** → real point at `WPOverlay.cs:232`, alt `item.alt + gethomealt(...)`,
  zero ground distance from Home. Its own cell divides by zero → `Math.Atan(+∞)` → prints
  **`90.0`**. WP1 is then measured from an aircraft that teleported straight up.

Neither shape can express "climb at 6° over N metres" — `pointlist` stores positions, not
trajectories. **There is no data entry in the grid that fixes the column without also
changing the uploaded mission.**

### The correct model (what the page draws)

**Altitudes are ASL throughout.** The one exception is `relAlt` ("release altitude"), which
is AGL because that's how a launch height is naturally known; `model()` converts it once
into `c.relAsl = homeAlt + relAlt` and nothing downstream touches `relAlt` again. Home
altitude is an input (`homeAlt`, default 100 m ASL) and is the ground plane of both charts.

```
release_asl    = home_asl + release_alt
top_of_climb_x = launch_distance + (target_asl − release_asl) / tan(pitch)
true_angle     = atan( (wp1_asl − target_asl) / (wp1_dist − top_of_climb_x) )
```

The two MP models measure from Home *at ground level*, so they are relative, not ASL —
`mpNone` uses `wpAlt − homeAlt`, `mpHome` uses `wpAlt − tgtAlt`. Getting `homeAlt` into
`mpNone` matters: at home 100 m ASL the default case reads 2.3°, at home 0 m it reads 4.2°.

Worked example baked in as the page defaults (home 100 ASL, release +30 m @ 150 m
downrange, 6° pitch, target 200 ASL, WP1 at 3000 m / 220 ASL, 2° limit):

| Case | WP1 Angle | vs 2° |
| --- | --- | --- |
| `TAKEOFF` no lat/lon | **2.3°** (+1.8) | fail |
| `TAKEOFF` at Home lat/lon | **0.4°** (−0.1) | pass |
| Actual geometry | **0.5°** | pass |

There is no "TAKEOFF row" column — removed on request. The `(blank)` / `90.0` behaviour it
showed is still described in "The mechanism" above and in the "why" prose; don't re-add it.

### The Adjust column

Truth row only. When the real geometry misses the limit, it answers "how much further out
does WP1 have to go?":

```
need_dist = top_of_climb_x + |wp1_asl − target_asl| / tan(limit)
adjust    = need_dist − wp1_dist          // shown when > 0.5 m, else "—"
```

`Math.abs` on the altitude delta is load-bearing: a *descent* to WP1 needs a longer leg for
the same reason a climb does, and without it the suggestion comes out negative and vanishes.
The cell's `title` carries the resulting absolute distance so the user can type it straight
into the grid rather than doing the addition.

It also fires in the `inside` case (`trueAng === null`) — that's deliberate; a WP1 buried in
the takeoff run is exactly when you most want to be told how far to push it out.

Spot values against the defaults (top of climb 816 m): `wpDist` 1000 → `+389 m`; same with
`limit` 5° → `+45 m`; `wpAlt` 150 (a descent) → `+1248 m`; `wpDist` 600 → `+789 m`.

Top of climb at 816 m. The verdict **flips on a data-entry choice that does not change how
the aircraft flies** — that is the point of the page. Keep any new default set that way; a
set where both MP cases agree makes the page argue nothing.

**Release distance is the load-bearing parameter.** Set release alt/dist to 0 (whole climb
modelled at 6° from the ground) and top of climb moves to 951 m, leaving 2.09° — a *fail*.
Same mission, opposite conclusion. The page exposes it as an input rather than hardcoding
it, deliberately. Don't collapse it back to a constant.

Second, separate failure mode — its own panel, in a `<details>` **collapsed by default**:
when WP1 is nearer than top of climb, the aircraft is still in the takeoff as it passes
over WP1's position, levels out beyond it, then turns back. Keep the two panels distinct —
conflating "angle is misreported" with "waypoint is physically unreachable in order" loses
the reader.

`chartOver()` is **dual-mode**, keyed off `c.inside` (`legDx <= 0`):

- **`c.inside` true** → draws your *actual* `wpDist`/`wpAlt`. Chip reads "applies to your
  numbers", caption opens "These are your numbers."
- **false** → synthetic WP1 at `c.topX * 0.55`; marker reads "WP1 (example)", chip reads
  "example", caption opens "Example, not your numbers" **and quotes your real WP1 distance**
  so the two can't be confused.

It was single-mode (always synthetic) until it was pointed out that the panel silently cited
a distance the user never typed while the main chart correctly flipped to "WP1 inside the
takeoff run". Don't regress it. Because the panel is collapsed, the chip is the *only*
signal of whether the condition is live — chip, marker suffix, and caption opener must stay
in agreement. Three places, one fact.

### Claim status

- **Verified from source:** everything in "The mechanism" above.
- **Retracted — do not repeat:** an earlier reply speculated that a coordinate-less
  `TAKEOFF` row "may not be truly (0,0) internally." The trace contradicts it — it hits
  `pointlist.Add(null)`, `last` stays Home, WP1's angle is *unchanged* by inserting it.
- **Unverified lead**, if the user reports WP1's angle moving anyway on insert:
  `CMB_altmode.SelectedValue = (int)temp.frame` at `GCSViews/FlightPlanner.cs:5382`
  changes the frame, which changes `WPOverlay.GetHomeAlt()` (`WPOverlay.cs:358`) for every
  row and hence every Δalt. That line is on the **mission-load** path, so it may not be the
  interactive cause. Confirm before asserting it.
- **Deliberately hedged, keep it hedged:** whether ArduPlane consumes or ignores lat/lon on
  `NAV_TAKEOFF` is version-dependent. The page says "verify against your firmware." This is
  a real aircraft on a catapult — do not upgrade this to a recommendation.

---

## Editing the pages

Single file each, three blocks in order: markup → `<style>` → `<script>` (IIFE, no build).

- Theming is token-level: palette on `:root`, redefined under
  `@media (prefers-color-scheme: dark)` **and** `:root[data-theme="dark"|"light"]`. Style
  through the tokens; never put component CSS inside the media query.
- SVG is generated as strings by `chartMain()` / `chartOver()`, both built on `frame()`.
  `frame(W, H, P, xMax, yMax, uid)` — **`uid` must stay unique per chart** (`"m"` / `"o"`);
  it namespaces the `<pattern>` and `<marker>` ids so the two inline SVGs don't collide.
- The second chart sits in `<details class="panel disclosure">`, collapsed by default. Class
  is `panel disclosure`, **not** `panel figure` — `.figure` sets its own `padding-bottom`
  and fights the disclosure padding. The native marker is suppressed and replaced by a CSS
  triangle that rotates on `[open]`.
- The collapsed chart still renders on load and needs no re-run when opened: SVG scales via
  `viewBox` + `width: 100%`, nothing is measured from layout. Don't add a resize/open hook.
- `chartOver`'s `xMax`/`yMax` use `Math.max(..., wpD/wpA)` — in real mode WP1's altitude can
  exceed `tgtAlt`, and without the max it draws off-canvas.
- `frame(W, H, P, xMax, yMin, yMax, uid)` takes a **`yMin` floor**, always `c.homeAlt`. Both
  charts' ground line, hatch, x-ticks and axis titles hang off `Y(yMin)`, never `Y(0)` —
  `Y(0)` would now be sea level, far below the canvas. Vertical ranges are built as
  `yMin + (peak − yMin) * factor`, not `peak * factor`, so the headroom stays proportional
  to the *visible* band rather than to the ASL number.
- Gridline labels start at `Math.ceil(yMin / yStep) * yStep` and skip any tick within 4% of
  `yMin`, so they don't collide with the ground-level label.
- The "About release distance" note is a nested `<details class="disclosure sub">` inside
  the controls panel — `.sub` strips the panel's border/padding so it reads as part of the
  form, not as a second card.
- Vertical scale is exaggerated ~4×, printed in the corner. Arcs/slopes are drawn in screen
  space; **every printed angle is the true angle.** Keep that note if you touch the scales.
- The amber path is drawn as **three separate polylines**, and the stroke encodes meaning —
  don't merge them back into one:

  | segment | width | style | meaning |
  | --- | --- | --- | --- |
  | home → release | 2 | dashed `5 3` | launch phase, least certain |
  | release → top of climb | 3.4 | dashed `5 3` | takeoff, pitch-held |
  | top of climb → WP1 | 3.4 | **solid** | the only leg `Angle` should be describing |

  Dashed = "inside the takeoff, invisible to the column"; solid = "the leg under discussion".
  The third polyline is emitted only when `!c.inside` — in the inside case there is no leg,
  so the chart correctly shows two segments, not three.
- Fonts are Windows-native by design (Bahnschrift / Corbel / Consolas) — no webfont URLs,
  which the artifact CSP would block anyway.
- Numbers use `.` as decimal separator in **both** languages, matching Mission Planner's own
  display. Intentional; do not localize to `,`.

### Headless check after any JS edit

Catches syntax errors, `NaN`/`undefined`/`Infinity` leaking into the SVG, drift between the
two language versions, and regressions in either `chartOver` mode. Write to `_chk.js` in
this folder, run, delete.

```js
const fs = require('fs');
for (const pg of ['takeoff-angle.html', 'takeoff-angle-uk.html']) {
  const src = fs.readFileSync(pg, 'utf8').match(/<script>([\s\S]*)<\/script>/)[1];
  for (const [mode, over] of [['default', {}], ['inside ', {wpDist:'600'}], ['sealvl ', {homeAlt:'0'}]]) {
    const vals = Object.assign({homeAlt:'100',relAlt:'30',relDist:'150',pitch:'6',
                                tgtAlt:'200',wpDist:'3000',wpAlt:'220',limit:'2'}, over);
    const store = {}, mk = id => ({value: vals[id], innerHTML:'', textContent:'', addEventListener(){}});
    global.document = { getElementById: id => store[id] || (store[id] = mk(id)),
                        querySelector:  s  => store[s]  || (store[s]  = mk(s)) };
    new Function(src)();                    // pages are IIFEs — no module cache to fight
    const svg = store['chart-main'].innerHTML + store['chart-over'].innerHTML;
    const cells = [...store['#verdict tbody'].innerHTML.matchAll(/class="num"[^>]*>([^<]+)</g)].map(m => m[1].trim());
    console.log(pg.padEnd(22), mode, '| bad:', String(/NaN|undefined|Infinity/.test(svg)).padEnd(5),
      '| cells:', cells.join(' '), '| flag:', store['overflag'].innerHTML.replace(/<[^>]+>/g, ''));
  }
}
```

Expected — `bad: false` on all six rows, and the two languages agreeing cell for cell:

| mode | WP1 cells (none / home / true) | note |
| --- | --- | --- |
| `default` | 2.3° / 0.4° / 0.5° | flag `example` |
| `inside`  | 11.3° / 1.9° / — | flag `applies to your numbers`, chip "no leg" |
| `sealvl`  | 4.2° / 0.4° / 0.9° | proves `homeAlt` reaches `mpNone` |

The `sealvl` row is the regression guard for the ASL refactor: if someone reintroduces
`Math.atan(c.wpAlt / c.wpDist)`, `default` and `sealvl` produce the same number and the bug
is invisible without it.

---

## Edits the user asked for — don't helpfully undo them

- **The `90.0°` label is gone from both diagrams** (was next to the vertical dashed line at
  x=0). The fact still lives in the verdict table's TAKEOFF cell and in the "why" prose.
  Removed on request; do not re-add.
- **`takeoff-angle-uk.html` has `hidden` on the "Чому це не виправити…" `<section>`** — the
  user's own edit. English still shows the equivalent section. This is an intentional
  divergence, not drift.
- Otherwise the two files stay in lockstep: every change so far has been applied to both.
