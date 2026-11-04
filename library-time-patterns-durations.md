# Date patterns and durations

Formatting and parsing dates by pattern (yyyy MM dd HH mm ss SSS, MMMM month names, EEEE weekdays; UTC), human and ISO 8601 durations in milliseconds, and relative times.

```warp
use time
```

## Examples

```warp
format_pattern(days_from_date(2026, 11, 4) * 86400000, "EEEE d MMMM yyyy")
```
→ `Wednesday 4 November 2026`

```warp
format_date(parse_pattern("04.11.2026", "dd.MM.yyyy"))
```
→ `2026-11-04`

```warp
parse_duration("1h 30m")
```
→ `5400000`

```warp
format_duration_long(5400000)
```
→ `1 hour 30 minutes`

```warp
format_iso_duration(parse_iso_duration("PT1H30M"))
```
→ `PT1H30M`

```warp
relative_time(0, 7200000)
```
→ `2 hours ago`

Source: [lib/time.warp](https://github.com/pannous/warp/blob/main/lib/time.warp). Back to the [[library reference|library-reference]].
