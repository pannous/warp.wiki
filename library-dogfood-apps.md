# Dogfood apps

Four small programs in [samples/apps](https://github.com/pannous/warp/tree/main/samples/apps) that use recent library modules the way an application would. Each runs as a plain program and prints exactly what its file in [test/apps/expected](https://github.com/pannous/warp/tree/main/test/apps/expected) holds; [test/apps/check_app_samples.sh](https://github.com/pannous/warp/blob/main/test/apps/check_app_samples.sh) runs them all with the bundled modules.

Each snippet below is the core step of an app. Its result was printed by running the lines before the last, then `print(…)` of the last line; texts print without quotes.

## recipe_scaler: exact fractions

[samples/apps/recipe_scaler.warp](https://github.com/pannous/warp/blob/main/samples/apps/recipe_scaler.warp) scales a recipe for 4 to 6 servings and to 1, and prints the amounts as mixed numbers in a table. It uses [[fractions|library-fractions]] and [[tables|library-tables]]. The amounts stay exact: 2 1/4 cups for 6 instead of 4 is 3 3/8, never 3.37499.

```warp
use fractions
mixed_text(parse_fraction("2 1/4") * (6 / 4))
```
→ `3 3/8`

## meeting_planner: free slots from busy intervals

[samples/apps/meeting_planner.warp](https://github.com/pannous/warp/blob/main/samples/apps/meeting_planner.warp) merges three calendars' busy times (minutes since midnight), cuts them out of the working day 09:00–17:30 and lists the slots long enough for a 45 minute meeting. It uses [[intervals|library-intervals]].

```warp
use intervals
busy = merge_intervals([extent(540, 600), extent(570, 660), extent(720, 840)])
subtract_intervals(extent(540, 1050), busy).map(e => text(e.lo) + "-" + text(e.hi))
```
→ `["660-720", "840-1050"]`

## name_matcher: duplicate names typed differently

[samples/apps/name_matcher.warp](https://github.com/pannous/warp/blob/main/samples/apps/name_matcher.warp) groups contacts that are the same person despite composed vs decomposed accents, the ﬁ ligature, full-width letters and ß vs SS. Its match key is `casefold(nfkc(name))`. It uses [[unicode|library-unicode]] and [[tables|library-tables]].

```warp
use unicode
key(name) := casefold(nfkc(name))
[key("ﬁona Ｌｅｅ") == key("Fiona Lee"), key("Sofia Strauß") == key("sofia STRAUSS")]
```
→ `[yes, yes]`

## comment_board: user text into HTML

[samples/apps/comment_board.warp](https://github.com/pannous/warp/blob/main/samples/apps/comment_board.warp) renders user comments into an HTML list. Markup typed by users is escaped, and entities they typed decode exactly once. It uses `use html` ([lib/html.warp](https://github.com/pannous/warp/blob/main/lib/html.warp)): html_escape and html_unescape.

```warp
use html
html_escape(html_unescape("<b>Tom &amp; Jerry</b> &copy;"))
```
→ `&lt;b&gt;Tom &amp; Jerry&lt;/b&gt; ©`

The older apps in the same folder are invoice_report (csv, money, tables), log_analyzer (regex, list, tables), todo_cli (json, os, file, cli; see [[library-cli]]), config_validator (toml, json, json_tools), dependency_resolver (semver, graphs) and site_generator (markdown, yaml, template, file).

Back to the [[library reference|library-reference]].
