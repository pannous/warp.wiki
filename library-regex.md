# Regular expressions (regex)

Matching, finding and replacing with regular expressions, and the capture groups of a match. Natively the patterns are
POSIX extended regular expressions (on macOS with `\s \w \d \b`), JS RegExp in the browser: write what both read alike
(no look-around, no backreferences, no `(?:…)` on Linux).

```warp
use regex
```

Each result was printed by running `use regex`, the lines before the last, then `print(…)` of the last line.

## matches, first_match, find_all, replace_all

```warp
matches("order 66", "[0-9]+")
```
→ `yes`

```warp
"order 66" matches "^order"
```
→ `yes`

```warp
first_match("order 66, then 7", "[0-9]+")
```
→ `66`

```warp
first_match("no digits", "[0-9]+")
```
→ `ø`

```warp
find_all("a1 b22 c333", "[0-9]+")
```
→ `['1', "22", "333"]`

```warp
replace_all("2026-11-05", "([0-9]+)-([0-9]+)-([0-9]+)", "$3.$2.$1")
```
→ `05.11.2026`


In a replacement `$1` … `$9` (or `${1}`) is a group and `$$` a dollar. Inside a warp text `"${1}"` is read as
interpolation, so write `"$1"`.

## match_groups and find_all_groups

`match_groups(text, pattern)`: the captured groups of the first match as a list of texts, ø when nothing matches.
`find_all_groups(text, pattern)`: the group lists of every match.

```warp
match_groups("v1.22", "v([0-9]+)[.]([0-9]+)")
```
→ `['1', "22"]`

```warp
match_groups("nope", "v([0-9]+)")
```
→ `ø`

```warp
find_all_groups("a=1, b=22", "([a-z])=([0-9]+)")
```
→ `[['a', '1'], ['b', "22"]]`

```warp
match_groups("ab", "(a)(x)?(b)")
```
→ `['a', "", 'b']`

```warp
line = "10.0.0.7 - - [05/Nov/2026:09:15:11 +0100] GET /api 401"
match_groups(line, "^([0-9.]+) .*[[]([^]]+)[]] ([A-Z]+) ([^ ]+) ([0-9]+)$")
```
→ `["10.0.0.7", "05/Nov/2026:09:15:11 +0100", "GET", "/api", "401"]`


Limits, while the host has no match-with-groups word (card core-regex-host-groups): the groups come through
`replace_all` with marker characters, so
- at most 9 groups (more raise an error);
- the text may not hold the characters chr(2) or chr(3) (it raises an error);
- no named groups (POSIX has none); a group that took no part is `""`, not ø.

See [samples/apps/log_analyzer.warp](https://github.com/pannous/warp/blob/main/samples/apps/log_analyzer.warp).

## Temporary files

`temp_folder()` and `delete_file(path)` are in the file module (`use file`):

```warp
temp_folder()
```
→ `/tmp`

```warp
p = temp_folder() + "/warp_wiki_example.txt"
write(p, "x")
[exists(p), delete_file(p), exists(p), delete_file(p)]
```
→ `[yes, yes, no, no]`


`temp_folder()` is `$TMPDIR` without its trailing `/`, else `/tmp`. `delete_file` gives yes when the file was there
and is removed; it calls C's unlink, so it works natively, not yet in a page.
