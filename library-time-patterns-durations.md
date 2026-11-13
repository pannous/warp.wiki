# Date patterns and durations

Formatting and parsing dates by pattern (yyyy MM dd HH mm ss SSS, MMMM month names, EEEE weekdays; UTC), human and ISO 8601 durations, and relative times. A text becomes a time by `as`: `"1h30m" as Duration`,
`"2026-10-07" as Instant`; a duration's plain text is `d as text`, `format` writes it in a style.

```warp
use time
```

## Examples

```warp
format("2026-11-04" as Instant, Pattern("EEEE d MMMM yyyy"))
```
→ `Wednesday 4 November 2026`

```warp
parse("04.11.2026", Pattern("dd.MM.yyyy")).date
```
→ `2026-11-04`

```warp
"1h 30m" as Duration as text
```
→ `1h 30m`

```warp
format("1h30m" as Duration, long: yes)
```
→ `1 hour 30 minutes`

```warp
format("1h30m" as Duration, iso: yes)
```
→ `PT1H30M`

```warp
relative_time(0, 7200000)
```
→ `2 hours ago`

Source: [lib/time.warp](https://github.com/pannous/warp/blob/main/lib/time.warp). Back to the [[library reference|library-reference]].
