# Pivot Play: live calls

`calls.json` is the public record of Pivot Play's NBA pre-game calls. It is rebuilt every 15 minutes.

## Locked calls (`calls`)

- Every call is locked by a commit in the engine repository at least 60 minutes before tip-off. `commit`, `locked_at_aest` and `pushed_at_utc` record when.
- `result` is settled only once the game is final. Misses stay on the record.
- `margin` is the projected margin from the picked side's view. The pick follows the win chance. In a near coin-flip the margin can point the other way, and it is then negative: a pick of MIL with a margin of -2.6 reads "projected margin: the other team by 2.6".
- A result is settled only from a finished game: full regulation minutes played and the scores not level.
- `market_side` is the betting market's favourite, where known. The `market_wins` and `market_losses` figures are that favourite's own record on the same games.
- `shadow` is a second model (Star power) computed at the lock beside the main one. It is shown for comparison and is no part of the record.
- `with_without` gives the shadow model's win chance for each side with and without its top-rated player.
- `shadow_backcalc` appears on calls locked before the shadow model existed. It was computed after the result from the inputs the locked call used, and is labelled as such. It is no call and counts toward nothing.
- `early_team_last` and `early_star_last` are the last early reads before the lock (see below), with their time in `early_last_at`, so the move from early read to locked call is visible.

## Upcoming games (`upcoming`)

- `early_team` (the Team model) and `early_star` (the Star power model) are early reads for games tipping within 48 hours, recomputed on every run from the latest results and injury reports. `early_at` is when.
- Early reads are labelled "early, assumes the current injury report holds until tip": each is what the model would say at the lock if the latest injury report stayed as it is. A read moves when a report changes or a new result comes in.
- Early reads are no calls: they never enter the record, and only the locked call counts.
- `model`, `pick` and `win_pct` stay empty until the game locks, when it moves to `calls`.

## General

- `label` is "Rehearsal" while the live path is in rehearsal.
- Times are Australian Eastern Standard Time (+10:00) unless a field name ends in `_utc`.
