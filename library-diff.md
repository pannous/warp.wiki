# Diffs and patches

Diffs of lists and texts by longest common subsequence, git-style unified diffs, applying them back (refusing a mismatched patch, naming the hunk), and a similarity ratio like difflib's.

```warp
use diff
```

## Examples

```warp
diff([1, 2, 3], [1, 3, 4])
```
→ `[["keep", 1], ["delete", 2], ["keep", 3], ["insert", 4]]`

```warp
unified_diff("a\nb\nc", "a\nx\nc")
```
→ 
```
--- a
+++ b
@@ -1,3 +1,3 @@
 a
-b
+x
 c
```

```warp
apply_patch("a\nb\nc", unified_diff("a\nb\nc", "a\nx\nc"))
```
→ 
```
a
x
c
```

```warp
similarity("kitten", "sitting")
```
→ `0.6153846153846154`

Source: [lib/diff.warp](https://github.com/pannous/warp/blob/main/lib/diff.warp). Back to the [[library reference|library-reference]].
