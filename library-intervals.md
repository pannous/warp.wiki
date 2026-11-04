# Intervals

Extents [lo, hi) or closed [lo, hi] over numbers or time Instants: overlap, intersection, union, merging, free slots (subtract) and an IntervalSet with stabbing queries.

```warp
use intervals
```

## Examples

```warp
extents_overlap(extent(1, 3), extent(3, 5))
```
→ `no`

```warp
merge_intervals([extent(5, 7), extent(1, 3), extent(2, 4)]).map(e => e.text())
```
→ `["[1, 4)", "[5, 7)"]`

```warp
subtract_intervals(extent(0, 10), [extent(2, 3), extent(8, 12)]).map(e => e.text())
```
→ `["[0, 2)", "[3, 8)"]`

```warp
interval_set([extent(0, 10), extent(5, 20)]).stabbing(7).map(e => e.text())
```
→ `["[0, 10)", "[5, 20)"]`

```warp
total_length([extent(1, 3), extent(2, 6)])
```
→ `5`

Source: [lib/intervals.warp](https://github.com/pannous/warp/blob/main/lib/intervals.warp). Back to the [[library reference|library-reference]].
