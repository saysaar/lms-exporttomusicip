# ExportToMusicIP: play counts and last-played dates never reach MIP

**Date:** 2026-08-27
**Symptom:** SugarCube sends `filter=z_Unplayed`, MIP keeps returning tracks that have been played.
**Status:** RESOLVED 2026-08-27. Five defects found, all fixed in a local 0.2.6 build and
verified live. Not yet published upstream — see the soak-test section at the end.

---

## Conclusion

The filter is not the problem. SugarCube sends it correctly, MIP applies it correctly.
MIP simply has no play data for most of the library, so `z_Unplayed` legitimately matches
tracks you have played many times.

Root cause: **ExportToMusicIP reads `tracks_persistent`, but the real play history lives in
Alternative Play Count.** The plugin has a pref to switch tables — `useapcvalues` — but it has
no UI control and no default, so it is permanently off.

---

## Evidence

### 1. The filter is being sent and honoured

From `buildMIPReq` in the LMS log:

```
http://localhost:10002/api/mix?&sizetype=tracks&size=20&song%3dZ:\music\...
    &style=0&variety=0&filter=z_Unplayed&recipe=1-Tweaked
```

(The `song%3d` looks wrong but is harmless — MIP percent-decodes the whole query string
before splitting it into parameters. Verified: `song%3d` and `song=` return byte-identical mixes.)

Direct tests against MIP:

| Test | Result |
|---|---|
| `filter=zzz_NoSuchFilter` | HTTP 500 — MIP validates filter names |
| `filter=z_Unplayed` | HTTP 200 — so the name is real |
| `filter=02_Indian` | Mix becomes entirely Indian — filters do reshape mixes |
| `/api/songs?filter=z_Unplayed` | 44,488 tracks of 109,199 total (~40%) |

### 2. MIP's per-track data is wrong or missing

`/api/getSong` dumps MIP's record for a track. Checked after a full, successful export:

| Track | APC (the truth) | MIP |
|---|---|---|
| Marvin Gaye — Nature Boy | played 2026-05-26 | *no* `playcount`, *no* `lastplayed` |
| Lata — Radha Na Bole | playcount 29, 2026-08-26 | `playcount 1`, `lastplayed` correct |
| Bix — Way Down Yonder in New Orleans | 17 | `playcount 1` |
| Cab Calloway — The Man from Harlem | 11 | `playcount 1` |

Nature Boy has a `rating` but no play data at all — `setRating` ran, `setPlayCount` and
`setLastPlayed` did not.

### 3. The export log proves it live

Debug export run 2026-08-27 08:31–08:33. Across ~1,000 consecutive tracks sampled:

```
track rating    = 5
track playCount = undef
lastPlayed      = undef
```

Zero `Set PlayCount` lines. Zero `Set LastPlayed` lines. The only MIP calls made were `setRating`.
Run ended: `Export successfully completed after 103 seconds.` — no errors, because there was
never any play data to fail on.

### 4. Ampersands are NOT the problem (ruled out)

Suspected because the library has `R&B *` and `Rock & Roll` folders. Ruled out:

- `getSong` with single-encoded `%26` → HTTP 200, returns the track.
- Only double-encoded `%2526` → HTTP 500.
- `getMusicIpURL` does `unescape()` then `uri_escape()`, producing single-encoded `%26`.
- Log confirms it live: `Set Rating = 5 for Z%3A%2Fmusic%2FJazz%20Bop%2F...%20%26%20Clark%20Terry...`

### 5. MIP accepts the values fine

`setPlayCount?song=<Mozambique>&count=29` → returns `1`, and `getSong` then reports
`playcount 29`. MIP is not the limiter. (Note: this was a live test write — Mozambique's MIP
playcount was changed from 1 to 29 on 2026-08-27. A corrected re-export will overwrite it.)

---

## The code

`ExportToMusicIP/Plugin.pm`

```perl
# line 111
my $table = ($apc_enabled && $prefs->get('useapcvalues')) ? 'alternativeplaycount' : 'tracks_persistent';

# line 115 — only tracks with native lastPlayed OR a rating are exported at all
$sql .= " where ... and ($whereLastPlayed is not null or tracks_persistent.rating > 0)";

# lines 220 / 236 — a null value sends nothing; MIP keeps its stale value
if ($playCount) { ... setPlayCount ... }
if ($lastPlayed) { ... setLastPlayed ... }
```

`useapcvalues` is listed in `Settings.pm` line 29, but:

- there is no `pref_useapcvalues` field in `HTML/EN/plugins/ExportToMusicIP/settings/settings.html`
- there is no string for it in `strings.txt`
- `initPrefs` gives it no default

So it can never be turned on from the settings page.

Confirmed by prefs on this system:

- `prefs/plugin/SugarCube.prefs` → `useapcvalues: '1'`  (SugarCube reads APC)
- `prefs/plugin/exporttomusicip.prefs` → key absent      (exporter reads tracks_persistent)

That is the whole discrepancy: 29 vs 1.

### Why `tracks_persistent` is empty

APC was restored from `APC_Backup_20260804-0653.xml` and the library was rescanned around
2026-08-16/18. APC kept the long history; LMS's native persistent stats were reset and have
only counted plays since. Hence `playcount 1` on fossilised entries and `undef` on the rest.

---

## Fix (not yet applied)

Stop LMS, then add one line to
`\\HTPC\data\docker\lms\prefs\plugin\exporttomusicip.prefs`:

```yaml
useapcvalues: 1
```

Start LMS, re-run the export with debug logging on.

**Undo:** stop LMS, delete that line.

**Why LMS must be stopped:** it caches prefs in memory and rewrites the file on shutdown,
so a live edit gets clobbered.

### Verification after the change

Same two tracks:

- Nature Boy should gain `lastplayed` = 2026-05-26
- Radha Na Bole should go from `playcount 1` to `29`

And the debug log should show real `track playCount =` values with matching
`Set PlayCount` / `Set LastPlayed` lines.

---

## Open / unverified

- **`useapcvalues` is in the `prefNames` list but has no form field.** Saving the settings page
  afterwards *might* blank it again. `mip_unrated_as_one: 1` is an equally undocumented pref that
  has survived in this prefs file, which suggests it won't — but that is inference, not evidence.
  Re-read the prefs file after next saving that page.
- **`z_Unplayed`'s actual definition has not been read.** Assumed to be "playcount 0 / empty".
  MIP does not expose filter definitions over HTTP and its data directory is not on the reachable
  share. If the filter still misbehaves once the play data is correct, open it in the MIP UI.
- **Tracks with APC history but no rating and no native `lastPlayed`** are excluded by the WHERE
  clause at line 115 even today. With `useapcvalues` on, `$whereLastPlayed` becomes
  `alternativeplaycount.lastPlayed`, which should pull them in — worth confirming after the fix.

---

## Addendum, 2026-08-27: two filter definitions, identical results

`z_Unplayed` was tried two ways:

1. `playcount is missing` (original)
2. `last played not in the last 8000 days`

Both returned the same tracks. Counts measured: 44,488 then 44,487, of 109,199 total — one
track's difference across both definitions and a full export in between. The same set.

**Why.** In `handleTrack`, `setPlayCount` and `setLastPlayed` run in the same pass, each guarded
by its own truthiness check. A track therefore either received both values or neither. There is
effectively no track with a playcount but no lastplayed, or the reverse — so the two definitions
select an identical population.

The library splits in MIP as:

- ~64,700 (59%) — fossil play data from before the August 2026 rescan
- ~44,500 (41%) — no `playcount`, no `lastplayed` at all (Nature Boy is here)

**Consequence: this cannot be fixed by editing the filter.** No expression over `playcount` and
`lastplayed` can distinguish "never played" from "played, but never exported to MIP". The data has
to be corrected first. `useapcvalues: 1` remains the fix.

### Filter design, once the data is right

Prefer **"last played more than N days ago"** over "playcount is missing" — the latter can only
express presence/absence, never recency.

Set N wide (a year or two). SugarCube already trims at 60 days from LMS stats, so a narrow MIP
filter duplicates that work and shrinks the candidate pool for nothing. Let MIP cast the wide net
and SugarCube do the fine-grained recency trim.

---

## Addendum, 2026-08-27: ratings — MIP's unrated count checks out

Question: MIP reports 59,964 unrated. With `mip_rating_threshold: 3`, everything below
3 stars should be unrated in MIP. Is 59,964 plausible?

**Yes.** It is within ~0.5% of the predicted value.

### Ratings Light counts

From `\\HTPC\data\docker\lms\RatingsLight\RL_Export_20260827-0910__Rated__*.m3u.txt`
(each file states its count on line 3):

| Stars | LMS value | Tracks |
|---|---|---|
| 0.5 | 10 | 6,986 |
| 1 | 20 | 789 |
| 1.5 | 30 | 732 |
| 2 | 40 | 3,160 |
| 2.5 | 50 | 4,044 |
| 3 | 60 | 22,799 |
| 3.5 | 70 | 7,516 |
| 4 | 80 | 7,534 |
| 4.5 | 90 | 275 |
| 5 | 100 | 10,856 |

- Below 3 stars: **15,711**
- 3 stars and above: **48,980**  ← what MIP should hold as rated
- Total rated in LMS: **64,691**

### The arithmetic

`48,980` is independent of library size. Observed 59,964 unrated implies ~49,235 rated
(using MIP total ~109,199), an excess of **~255**.

Caveat: 109,199 is *estimated* from the byte count of `/api/songs`, not an exact count.
The 48,980 figure is solid; the 255 is soft. Read MIP's rated count directly to firm it up.

### Why the small excess

`handleTrack` line 204: `if ($rating && $rating > 0)`. A track demoted below 3 stars maps to
0 and `setRating` is skipped — **the export never clears a rating in MIP**. Tracks demoted since
an earlier export keep their old MIP star. ~255 demotions is plausible.

### More important: the star mapping is heavily compressed

`mapRatingToMip` with threshold 3 stretches LMS 60–100 onto MIP 1–5:

| LMS | MIP |
|---|---|
| 3 stars (60) | 1 |
| 3.5 stars (70) | 1 |
| 4 stars (80) | 3 |
| 4.5 stars (90) | 4 |
| 5 stars (100) | 5 |

30,315 tracks (3s + 3.5s — nearly two-thirds of everything rated) collapse to MIP 1 star,
and the scale jumps 1 → 3 with nothing at 2.

MIP 2 is only reachable from LMS 72–79, which half-star ratings never produce. The
`track rating = 2` seen in the export log comes from APC `autorating` drifting values off the
half-star grid.

**If any filter or recipe leans on MIP star values, this compression matters more than the 255.**

### Unverified observation worth testing

- Unrated in LMS: 109,199 − 64,691 = **44,508**
- `z_Unplayed` currently holds: **44,487**

Twenty-one apart in ~44,500. Very likely the same set of tracks. Plausible mechanism: the WHERE
clause at line 115 means a track that is unrated *and* has no native `lastPlayed` is never sent to
MIP at all — so it ends up with neither a rating nor play data.

**Not verified.** Test in the MIP UI: filter unrated AND unplayed, see whether the count stays
near 44.5k.

### Correction: exact LMS library total

LMS reports **Total Tracks: 109,384**. The earlier figure of 109,199 was an estimate derived from
the byte count of `/api/songs` and should not be used.

Recomputed:

| Quantity | Value |
|---|---|
| LMS total tracks | 109,384 |
| Rated in LMS | 64,691 |
| Unrated in LMS | 44,693 |
| Should be rated in MIP (>= 3 stars) | 48,980 |
| Should be unrated in MIP | 60,404 |
| MIP actually reports unrated | 59,964 |
| **Excess rated in MIP** | **440** |

Still ~0.4%, same cause: ratings are never cleared (line 204).

**Caveat:** this assumes MIP's library is also 109,384. The `/api/songs` byte-estimate suggested
~109,199, about 185 fewer — but that is not an exact count, so it is unknown whether MIP is
genuinely missing ~185 tracks. If MIP holds 109,199, the excess is 255 rather than 440.
MIP exposes no endpoint that reports a library total (`/api/getStatus` returns only `idle`,
`/api/statistics` 500s). Read the total from the MIP UI to settle it.

Also updated: LMS unrated is 44,693 against `z_Unplayed`'s 44,487 — 206 apart, ~0.5%.
The "same set" hypothesis stands.

### Why Ratings Light exports 64,691 and not 109,384

RL only exports **rated** tracks — one `..._Rated__X_stars` playlist per rating value. A track with
no rating appears in none of them.

109,384 - 64,691 = **44,693 never-rated tracks**. Nothing is missing.

(That 44,693 is the same figure that sits within 0.5% of `z_Unplayed`'s 44,487.)

### RL rounds to the nearest half-star (affects the threshold arithmetic)

Verified by tracing two APC-drifted off-grid ratings through the export files:

| Track | LMS rating | Appears in |
|---|---|---|
| Walter Fuller / Earl Hines - I Love You Because I Love You [12076-A] | 83 | **4 stars** |
| Mel Torme - I Let a Song Go Out of My Heart | 99 | **5 stars** |

Rounding, not flooring. So RL buckets span +/-5: the "3 stars" file holds ratings **55-64**.

**Consequence:** the export threshold cuts at exactly 60, so tracks rated 55-59 sit inside RL's
3-star bucket but map to 0 and export as unrated. The figure **48,980 ("should be rated in MIP")
is therefore an upper bound**, and the excess in MIP is **at least 440**, not exactly 440.

Scale: of 234 rated tracks in the current WorkingSet, 2 were off-grid (~1%), and 55-59 is a
fraction of that. Tens of tracks, not thousands. Conclusion unchanged — ratings are never
cleared (line 204) — but treat 440 as a floor.

---

# RESOLUTION — 2026-08-27

Five defects, all in ExportToMusicIP. Fixed in a local **0.2.6** build
(`d:\Documents\coding\Export to MusicIP\ExportToMusicIP\`) and verified by live export.
Upstream is AF-1/lms-exporttomusicip 0.2.5. See `CHANGES-0.2.6.md` for the PR-facing writeup.

## The five defects

| # | Defect | Effect before the fix |
|---|---|---|
| 1 | Rating scale stretched onto 0–5 and patched the zero with `\|\| 1` | 3 and 3.5 stars both became MIP 1; MIP 2 unreachable |
| 2 | Call site tested `$rating` before calling the mapper | `mip_unrated_as_one` could never fire, whatever its value |
| 3 | SQL required a rating or a play date | unrated tracks never selected, so fix 2 had nothing to act on |
| 4 | Mapper received undef once fix 2 landed | warnings under `use warnings` |
| 5 | `if ($rating && $rating > 0)` skipped the send | ratings could rise but never fall; ~254 stale ratings stuck in MIP |

Plus a sixth, in the UI rather than the logic: **`useapcvalues` had no control on the settings
page** despite being registered in `Settings.pm`'s pref list. The only way to enable APC play
history was to hand-edit the prefs file — and being in the pref list with no form field, a
settings-page save could plausibly wipe it. A Yes/No dropdown was added, shown only when APC is
installed. It wrote the pref correctly on first use.

**Default behaviour is unchanged** for a user at `mip_rating_threshold: 0` without
`mip_unrated_as_one` — verified by running the old and new mappers side by side across every
threshold. Threshold 4 is also byte-identical. Thresholds 1–3 change, which is the point, but it
is a behaviour change for anyone already using them and should be disclosed upstream.

## Verified results

**Ratings.** Every band now maps as agreed with AF-1 on the forum in June:
unrated → 1, 3★ → 1, 3.5★ → 2, 4★ → 3, 4.5★ → 4, 5★ → 5, 0.5–2.5★ → unrated.
Canaries: an LMS-unrated track (Lefty Frizzell) now reads `rating 1`; a 3.5★ track (Elvis medley)
now reads `rating 2`, where it previously read 1.

**Ratings can now be cleared.** `setRating&rating=0` was tested directly against MIP — it returns
`1` and *erases* the field rather than storing a zero (recorded in
`docs/MIP_1.9_Undocumented_Reference.md` §H.1). Hundreds of `Set Rating = 0` lines appeared in the
first export after fix 5, with zero failures.

**Play history.** With `useapcvalues` on, APC's real counts and dates reach MIP for the first time.
Nature Boy — the track that started this investigation — went from *no play data at all* to
`playcount 6`, `lastplayed` late May 2026.

**Counts.** LMS 109,384 tracks; MIP 109,198 — **186 LMS tracks are missing from MIP** and can never
be mixed. Worth investigating separately. MIP unrated fell 59,964 → 15,681 against a prediction of
15,711, a 0.2% match.

**The original symptom is gone.** Same seed, same filter as the first failing case this morning:

| | Before | After |
|---|---|---|
| `z_Unplayed` mix vs unfiltered | byte-identical | entirely different list |
| the seed itself | returned first every time | filtered out, having been played |
| sampled result | played tracks throughout | Roy Wood "Wake Up" — `rating 5`, no play history |

**`z_Unplayed` grew, 44,484 → 61,060, and that is correct.** The filter excludes unrated tracks.
~44,283 tracks became rated and therefore eligible; tracks that gained APC history dropped out.
The membership is now right even though the count is larger. Expect a much bigger candidate pool
and more drift from the seed — a filter/recipe question now, not a data one.

## Export timings

| Build | Tracks covered | Duration |
|---|---|---|
| 0.2.5 stock | ~64,691 (rated or played) | 103–107 s |
| + fixes 1–4 | 109,384 (all) | 184 s |
| + fix 5 (clearing) | 109,384 | 201 s |
| + APC values | 109,384 | 273 s |

`postscanexport: 1` is set, so a library scan now triggers a ~4.5 minute export rather than ~100
seconds. Not a fault, but worth knowing.

## Soak test — before publishing upstream

AF-1 said twice that he cannot test this himself ("I can't test this because I don't have/use
MIP"). A production soak is the most useful thing to bring him, and answers his only stated
objection. Watch for:

1. **Repeated exports** — scheduled and post-scan paths, which have not been exercised with the
   new code. `postscanexport` fires after any library scan.
2. **`Failure setting` / `Failed to call` in the log** — zero so far across three full runs.
3. **The settings page** — open and save it a few times, then re-read `exporttomusicip.prefs` and
   confirm `useapcvalues` and `mip_unrated_as_one` both survive.
4. **Real listening** — whether SugarCube chains actually improve. The count and the canaries say
   the data is right; only listening says the result is good.
5. **No regression in APC, Ratings Light or SugarCube.**

## Still open

* **Ratings only clear when the track is selected.** With `mip_unrated_as_one` off, an unrated
  track with no play date is still never sent, so a stale MIP rating on such a track persists.
  Narrow, and not worth more code.
* **Whether `setPlayCount` / `setLastPlayed` accept 0 as a clear**, the way `setRating` does. Only
  `setRating` was tested — `MIP_1.9_Undocumented_Reference.md` §T item 12.
* **The 186 tracks in LMS but not MIP.** Unanalysed, or path-mismatched. Untouched.
* **The 51–59 rating band.** Tracks drifted just under 3 stars by APC go to MIP unrated rather than
  1. Measurement showed the band is at most a few dozen tracks, so no floor pref was built.
