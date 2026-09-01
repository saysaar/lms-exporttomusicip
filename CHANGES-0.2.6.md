# ExportToMusicIP 0.2.6 — four fixes

Built 2026-08-27 from upstream 0.2.5 (AF-1/lms-exporttomusicip, main).
Diff is four lines. Syntax-checked with `perl -c`.

**Default behaviour is unchanged.** With `mip_rating_threshold: 0` (the default) and
`mip_unrated_as_one` unset, every rating maps exactly as it did in 0.2.5, and the SQL
query is byte-identical. Nothing here affects a user who hasn't opted in.

---

## 1. Rating scale: stretch onto 1–5, not 0–5

```perl
-	return int(($lmsRating - $lmsMin) / $lmsRange * 5 + 0.5) || 1;
+	return 1 + int(($lmsRating - $lmsMin) / $lmsRange * 4 + 0.5);
```

The plugin's own help text says *"ratings from 3 stars upward are stretched to
MusicIP 1–5."* The old formula stretched onto **0–5** and patched the resulting zero
with `|| 1`, so with threshold 3 the five half-star values landed at 0, 1.25, 2.5,
3.75, 5 — rounding to 1, 1, 3, 4, 5. Two ratings collapsed onto 1 and MIP 2 was
unreachable.

Stretching onto 1–5 makes the code match the documentation:

| LMS | 0.2.5 | 0.2.6 |
|---|---|---|
| 3 stars (60) | 1 | 1 |
| 3.5 stars (70) | **1** | **2** |
| 4 stars (80) | 3 | 3 |
| 4.5 stars (90) | 4 | 4 |
| 5 stars (100) | 5 | 5 |

Thresholds 1, 2 and 4 were checked too — none regress. At threshold 4 there are only
three possible input values, so gaps remain; that is unavoidable, and identical to 0.2.5.

## 2. `mip_unrated_as_one` could never fire

```perl
-					'rating' => ($rating ? mapRatingToMip($rating) : 0),
+					'rating' => mapRatingToMip($rating),
```

`mapRatingToMip` opens with

```perl
if ($prefs->get('mip_unrated_as_one')) {
    return 1 if !$lmsRating || $lmsRating < 10;
}
```

but the call site only called it when `$rating` was already truthy. A null rating
never reached the function, so the `!$lmsRating` test was unreachable and the pref
did nothing regardless of its value.

## 3. `mapRatingToMip` normalises undef

```perl
-	my $lmsRating = shift;
+	my $lmsRating = shift || 0;
```

Consequence of fix 2 — the function now receives undef, and `undef < $threshold * 20`
would warn under `use warnings`. Rating 0 and unrated are equivalent in LMS, so
coercing to 0 is safe and keeps every branch behaving as before.

## 4. Unrated tracks were excluded by the query

```perl
-		$sql .= " where ... and ($whereLastPlayed is not null or tracks_persistent.rating > 0)";
+		$sql .= " where ...";
+		$sql .= " and ($whereLastPlayed is not null or tracks_persistent.rating > 0)" unless $prefs->get('mip_unrated_as_one');
```

Even with fixes 2 and 3, an unrated track still had to have a `lastPlayed` value to be
selected at all. Setting `mip_unrated_as_one` is a statement that unrated tracks should
reach MIP, so the filter is dropped in that case only.

**Cost:** with the pref set, the export covers the whole library rather than only rated
or played tracks. On a 109k-track library that takes roughly three minutes instead of
about 100 seconds. Users who leave the pref unset see no change at all.

---

## Verified output

`mapRatingToMip` extracted from the built file and exercised directly against a mock
prefs object.

**Threshold 0, pref unset — the default. Identical to 0.2.5:**

```
unrated→0  10→1  20→1  30→2  40→2  50→3  60→3  70→4  80→4  90→5  100→5
```

**Threshold 3 with `mip_unrated_as_one: 1`:**

```
unrated→1  10→0  20→0  30→0  40→0  50→0  60→1  70→2  80→3  90→4  100→5
```

Resulting bands: 60–64→1, 65–74→2, 75–84→3, 85–94→4, 95–100→5. Off-grid values from
APC's automatic rating land sensibly (83→3, 99→5).

---

## Still open, deliberately not changed

**Ratings are never lowered or cleared.** `handleTrack` line ~204 is
`if ($rating && $rating > 0)`, so a track that maps to 0 is skipped and MIP keeps its
previous star. Demotions therefore never propagate. Fixing this needs `setRating` to
accept 0 as a clear — untested against MIP, and the success check
`if ($result && $result > 0)` would read a 0 response as a failure. Left alone until
that is established empirically.
