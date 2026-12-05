# Pivot Play: live calls

`calls.json` is the public record of Pivot Play's NBA pre-game calls. It is rebuilt every 15 minutes.

- Every call is locked by a commit in the engine repository at least 60 minutes before tip-off. `commit`, `locked_at_aest` and `pushed_at_utc` record when.
- `result` is settled only once the game is final. Misses stay on the record.
- `label` is "Rehearsal" while the live path is in rehearsal.
- `market_side` is the betting market's favourite, where known. The `market_wins` and `market_losses` figures are that favourite's own record on the same games.
- `shadow` is a second model running alongside the main one. It is shown for comparison and isn't part of the record.
- `with_without` gives the shadow model's win chance for each side's top-rated player's team, with and without him.

Times are Australian Eastern Standard Time (+10:00) unless a field name ends in `_utc`.
